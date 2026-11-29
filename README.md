# TelegramSender

**Version 1.3.4** — https://github.com/Fo170/TelegramSender

Envoi bas niveau de messages Telegram pour **ESP8266 et ESP32** (header-only, fonction synchrone `sendMessage()` et polling `getUpdatesBody()`).

## Caractéristiques

- `int sendMessage(const String&)` → `int` (`TelegramError`, 0 = succès), **aucune allocation heap en retour**.
- **Session TLS persistante** (v1.3.0) : `WiFiClientSecure` membre de la classe, un seul handshake TLS (mbedTLS/BearSSL) à la connexion, puis requêtes **HTTP/1.1 keep-alive** réutilisées. Plus de handshake recréé à chaque appel → heap stable, plus de fragmentation (l'ancien comportement provoquait des `abort()`/reboot sur ESP32 après quelques heures).
- `String getUpdatesBody(unsigned long offset, int& httpCode)` : corps JSON brut de `getUpdates` sur la **même** session (polling efficace, pas de reconnexion à chaque poll).
- `void endSession()` : ferme explicitement la session TLS (le handshake sera refait à la prochaine requête), utile en cas de perte WiFi prolongée.
- Envoi en **POST** (pas de limite d'URL, message hors ligne de requête) ; le succès vérifie le champ `"ok":true` de la réponse, pas seulement le code HTTP.
- TLS par certificat : `TELEGRAM_ROOT_CA` (Go Daddy Root CA - G2) en PROGMEM, validation BearSSL (ESP8266) / mbedTLS (ESP32). `setCertValidation(false)` → `setInsecure()` (uniquement si l'horloge n'est jamais synchronisée).
- Configuration : `setEnabled(bool)` (défaut `true`), `setTestMode(bool)` (défaut `false`, affiche sur Serial au lieu d'envoyer), `setCertValidation(bool)` (défaut `true`), `setParseMode(const String&)` (défaut `"Markdown"` ; `""` = texte brut).
- `static const char* errorText(int code)` : texte des codes retour, sans dépendance externe.
- Gestion évoluée (queue, retry, throttling) : **hors de cette lib**, à faire dans une librairie de plus haut niveau.

## Nouveautés v1.3.0

| Avant (≤ 1.2.0) | Depuis 1.3.0 |
|---|---|
| `WiFiClientSecure` + `HTTPClient` **locaux**, recréés (handshake TLS complet) à chaque appel | `WiFiClientSecure` **membre** : un seul handshake à la connexion, réutilisé (keep-alive) |
| HTTP géré par `HTTPClient` | Requête HTTP/1.1 brute sur la session TLS (`_httpRequest`), fermeture/recréation automatique si `Connection: close` ou coupure |
| `sendMessage()` seul point d'entrée | Ajout de `getUpdatesBody(offset, httpCode)` (GET `getUpdates` sur la même session) |
| — | Ajout de `endSession()` (fermeture explicite de la session) |

**Impact mémoire** : les buffers mbedTLS (~10-30 Ko selon la plateforme) restent **alloués en permanence** pour la durée de la session, au lieu d'être alloués/libérés à chaque appel. C'est le compromis voulu : heap stable, un seul handshake. Deux instances = deux sessions (buffers dupliqués).

## Correctifs v1.3.1

La v1.3.0 (session persistante) échouait sur **ESP32** : le message de boot partait en « Erreur HTTP / handshake TLS » avec des logs `setSocketOption(): fail on 0, errno: 9`. Quatre bugs corrigés :

1. **Lecture de la réponse cassée (critique)** — `WiFiClientSecure::read()` renvoie **-1** tant que `available() == 0` (données pas encore reçues). L'ancien code abandonnait immédiatement, or la réponse Telegram arrive en ~100-500 ms → elle n'était **jamais** lue (`httpCode` restait à -1). `_readLine()`/`_readBody()` **patientent** maintenant : poll de `available()` + `delay(1)` tant que la connexion est ouverte, timeout global 5 s.
2. **Bruit `setSocketOption(): fail on 0`** — `stop_ssl_socket()` remet `sslclient->socket` à 0 ; appeler `setNoDelay()`/`setTimeout()` **avant** `connect()` exécutait `setsockopt(0, …)` → `EBADF` (fd 0 invalide). Sur ESP32 ces appels sont déplacés **après** un `connect()` réussi, et le timeout est passé directement : `connect(host, 443, 3000)`. (ESP8266/BearSSL : inchangé, `setTimeout(3000)` avant `connect()`, pas d'impact.)
3. **Envoi partiel** — `mbedtls_ssl_write` n'écrit **qu'un record TLS par appel** (retour partiel possible). `_httpRequest()` écrit en **boucle** jusqu'à tout envoyer (avant : échec dès un envoi partiel, grosses requêtes tronquées).
4. **Boucle infinie potentielle** — `available()` peut renvoyer **-1** (erreur), qui est truthy : tous les tests sont maintenant `> 0`.

Aucun changement d'API ni de config : `TelegramControl` et les appels existants fonctionnent sans modification.

## Correctifs v1.3.3 — CORRECTIF CRITIQUE

**Sur ESP32, `WiFiClientSecure::setTimeout()` attend des SECONDES, pas des millisecondes.**

L'appel `_tls.setTimeout(3000)`, écrit en pensant à des millisecondes, posait en réalité un timeout de **3000 secondes (50 minutes)** sur la lecture **et** l'écriture TLS. Le code source du core 2.x le confirme :

```cpp
int WiFiClientSecure::setTimeout(uint32_t seconds) {
    _timeout = seconds * 1000;      // 3 000 000 ms
    tv.tv_sec = seconds;            // SO_RCVTIMEO = 3000 s
    setSocketOption(SO_SNDTIMEO, …);// SO_SNDTIMEO = 3000 s
}
```

**Conséquence observée** : si Telegram cessait de répondre au milieu d'un échange, `sendMessage()` bloquait jusqu'à 50 minutes. Sur un firmware qui surveille ses tâches (chien de garde applicatif de type « la boucle n'a pas avancé depuis 120 s → redémarrer »), la carte était déclarée figée puis **redémarrée**, sans aucun message d'erreur. Symptôme : des reboots « Reset logiciel » inexpliqués, le dernier jalon du journal pointant sur le module qui venait d'envoyer un message.

**Correctif** : `_tls.setTimeout(3)` sur ESP32 (3 secondes), ce qui remet aussi le timeout du `Stream` à 3000 ms — cohérent avec le 3ᵉ argument de `connect(host, 443, 3000)`.

⚠️ **La branche ESP8266 est inchangée** : BearSSL hérite de `Stream::setTimeout()`, qui attend des **millisecondes** — `3000` y vaut bien 3 s.

⚠️ **Piège générique** : `WiFiClient::setTimeout()` et `WiFiClientSecure::setTimeout()` prennent des **secondes** sur ESP32 (et sur ESP8266 pour `WiFiClient`), alors que `Stream::setTimeout()` prend des millisecondes. Toujours vérifier l'unité de la classe réellement appelée.

Aucun changement d'API : seul le comportement en cas de non-réponse change.

## Correctifs v1.3.4 — le handshake TLS n'était borné par rien

`connect(host, 443, 3000)` ne borne que le **TCP** (`select`) et les E/S (`SO_RCVTIMEO`/`SO_SNDTIMEO`). Le **handshake mbedTLS**, lui, boucle tant que `mbedtls_ssl_handshake()` renvoie `WANT_READ`/`WANT_WRITE`, et ne s'arrête que sur `sslclient->handshake_timeout` — dont le **défaut du core 2.0.17 est 120 000 ms** :

```cpp
// ssl_client.cpp (core 2.0.17)
while ((ret = mbedtls_ssl_handshake(&ssl_client->ssl_ctx)) != 0) {
    if (ret != MBEDTLS_ERR_SSL_WANT_READ && ret != MBEDTLS_ERR_SSL_WANT_WRITE) return handle_error(ret);
    if ((millis() - handshake_start_time) > ssl_client->handshake_timeout) return -1;   // 120 000 ms par défaut
    vTaskDelay(2);
}
```

**Conséquence observée** (ESP32_TELEGRAM, 29/11/2026) : sur un lien WiFi **muet** — associé, mais plus aucun paquet — un envoi bloquait `loop()` **2 minutes**. Le superviseur anti-gel de ce firmware (seuil 120 s) ne pouvait pas distinguer « handshake lent » de « cœur applicatif gelé » : il appelait `abort()`. **34 crashs**, tous « panic », avec la signature `jalon 'core1: supervision parc'` puis `'ABORT core1 (hb=… figé)'`.

**Correctif** : `setHandshakeTimeout(10)` (en **secondes**) est appliqué avant `connect()` dans `_ensureSession()`. Surchargeable par l'appelant :

```cpp
telegramCtrl.setHandshakeTimeout(5);   // 5 s au lieu de 10 s
```

- L'unité est la **seconde** : `WiFiClientSecure::setHandshakeTimeout(v)` fait `handshake_timeout = v * 1000`.
- Aucun appel système n'est fait avant `connect()` → pas de régression du piège `setSocketOption(): fail on 0` (v1.3.1).
- `stop_ssl_socket()` **préserve** `handshake_timeout` à travers son `memset` : une seule affectation suffit, elle survit aux reconnexions.
- Un handshake qui échoue au bout de 10 s retourne proprement `TELEGRAM_HTTP_ERROR` ; l'appelant peut réessayer au cycle suivant.

⚠️ **Corollaire de dimensionnement** : tout superviseur applicatif doit avoir un seuil **supérieur** au pire blocage possible d'une lib. Avec 10 s ici, un seuil de 120 s garde 110 s de marge.

## Plateformes

- **Officiellement supportées** : ESP8266 (BearSSL, `setBufferSizes(1024,1024)`) et ESP32.
- Autres plateformes : tentative générique (`WiFi.h` + `HTTPClient.h`), compilable mais **non testée**.

## Token et chat ID

**Jamais en clair dans le code.** Définir à la compilation (avant l'include) :

```cpp
#define TELEGRAM_BOT_TOKEN  "123456:ABC..."
#define TELEGRAM_CHAT_ID    "123456789"
#include <TelegramSender.h>
```

## Prérequis

- **NTP obligatoire** pour la validation BearSSL : `configTime()` avant le premier `sendMessage()`, sinon `TELEGRAM_NO_CLOCK`.
- WiFi connecté (`TELEGRAM_NO_WIFI` sinon), heap ≥ `TELEGRAM_MIN_HEAP` (`TELEGRAM_LOW_HEAP` sinon).
- `TELEGRAM_MIN_HEAP` (défaut `12000`) : seuil de heap minimal pour un envoi, surchargeable à la compilation (`-DTELEGRAM_MIN_HEAP=8000` pour les devices à RAM serrée, ex. le coulométre dont le heap de repos est ~10 Ko).
- **`setParseMode()`** : le mode par défaut `"Markdown"` interprète `_`, `*`, `` ` ``… Si votre message contient ces caractères (ex. `moyenne_1h`), Telegram répond HTTP 400 : passez `""` (texte brut) ou échappez-les vous-même.

## Exemple

Voir `examples/TelegramDemo/TelegramDemo.ino` (compile avec `platformio run` dans `examples/TelegramDemo`).

## Licence

GPL-3.0-only — Olivier FOURNET, https://github.com/Fo170
