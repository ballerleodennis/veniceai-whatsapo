Kurz zur Technik: reines HTML kann keinen Webhook empfangen — Meta schickt eine POST-Anfrage an eine URL, und die muss serverseitig beantwortet werden. Deshalb ist **eine einzige PHP-Datei** (`api.php`) unvermeidlich. Alles andere ist HTML/CSS/JS: Einrichtungsassistent, Statusanzeige, Test-Chat, Konfiguration schreiben. Du lädst hoch, öffnest die Seite, klickst dich durch — kein Editor, kein JSON-Gefummel.

## Paket

```
veniceai/
├── .htaccess
├── index.html
├── README.txt
├── config.example.json
├── api.php
└── assets/
    ├── app.css
    └── app.js
```

**Deine Webhook-URL wird:** `https://leops4.unaux.com/veniceai/api.php`

---

### `.htaccess`
```apache
Options -Indexes
DirectoryIndex index.html

<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /veniceai/

  RewriteCond %{HTTPS} off
  RewriteCond %{HTTP:X-Forwarded-Proto} !https
  RewriteRule ^(.*)$ https://%{HTTP_HOST}/veniceai/$1 [R=301,L]
</IfModule>

<FilesMatch "^(config\.json|config\.example\.json|schema\.sql|env\.php)$">
  Require all denied
</FilesMatch>

<IfModule mod_php.c>
  php_value memory_limit 256M
  php_value max_execution_time 120
</IfModule>
```

### `config.example.json`
```json
{
  "BASE_PATH": "/veniceai",
  "ADMIN_TOKEN": "",
  "DB_HOST": "localhost",
  "DB_NAME": "",
  "DB_USER": "",
  "DB_PASS": "",
  "VENICE_API_KEY": "",
  "VENICE_MODEL": "venice-uncensored-1-2",
  "TEMPERATURE": 0.8,
  "MAX_TOKENS": 1200,
  "WEB_SEARCH": "auto",
  "SYSTEM_PROMPT": "Du bist Venice. Antworte knapp, direkt und ohne Floskeln.",
  "HISTORY_TURNS": 16,
  "STT_MODEL": "openai/whisper-large-v3",
  "STT_LANGUAGE": "de",
  "TTS_MODEL": "tts-gradium-v1",
  "TTS_VOICE": "Emma",
  "TTS_LANGUAGE": "de",
  "TTS_MAX_CHARS": 1200,
  "META_VERIFY_TOKEN": "",
  "META_APP_SECRET": "",
  "META_ACCESS_TOKEN": "",
  "META_PHONE_ID": "",
  "META_API_VERSION": "v23.0",
  "ALLOWED_NUMBERS": "",
  "RATE_LIMIT": 20,
  "MEDIA_MAX_MB": 12
}
```

### `api.php`
```php
<?php
declare(strict_types=1);

const ROOT = __DIR__;
const CFG_FILE = ROOT . '/config.json';
const VENICE_BASE = 'https://api.venice.ai/api/v1';
const META_BASE = 'https://graph.facebook.com';

$BOOTSTRAP = !is_file(CFG_FILE);
$CFG = $BOOTSTRAP ? [] : (json_decode((string) @file_get_contents(CFG_FILE), true) ?: []);

function cfg(string $k, mixed $d = null): mixed { global $CFG; return $CFG[$k] ?? $d; }
function json_out(mixed $data, int $code = 200): never {
    http_response_code($code);
    header('Content-Type: application/json; charset=utf-8');
    echo json_encode($data, JSON_UNESCAPED_UNICODE);
    exit;
}
function base_path(): string {
    $p = '/' . trim((string) cfg('BASE_PATH', '/veniceai'), '/');
    return $p === '/' ? '' : $p;
}
function admin_ok(): bool {
    global $BOOTSTRAP;
    if ($BOOTSTRAP) return true;
    $t = (string) ($_GET['t'] ?? $_SERVER['HTTP_X_ADMIN_TOKEN'] ?? '');
    return $t !== '' && hash_equals((string) cfg('ADMIN_TOKEN'), $t);
}
function need_admin(): void { if (!admin_ok()) json_out(['error' => 'token'], 403); }
function allowed_senders(): array {
    $out = [];
    foreach (explode(',', (string) cfg('ALLOWED_NUMBERS', '')) as $n) {
        $n = preg_replace('/\D+/', '', $n) ?? '';
        if ($n !== '') $out[] = $n;
    }
    return $out;
}
function media_max(): int { return (int) cfg('MEDIA_MAX_MB', 12) * 1024 * 1024; }

function db(): PDO {
    static $pdo = null;
    if ($pdo instanceof PDO) return $pdo;
    $dsn = sprintf('mysql:host=%s;dbname=%s;charset=utf8mb4',
        (string) cfg('DB_HOST', 'localhost'), (string) cfg('DB_NAME', ''));
    $pdo = new PDO($dsn, (string) cfg('DB_USER', ''), (string) cfg('DB_PASS', ''), [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
        PDO::ATTR_EMULATE_PREPARES => false,
    ]);
    return $pdo;
}

function state_get(string $id): array {
    $st = db()->prepare('SELECT history, model, voice, voice_id FROM wa_state WHERE wa_id = ?');
    $st->execute([$id]);
    $r = $st->fetch();
    if (!$r) $r = ['history' => '[]', 'model' => (string) cfg('VENICE_MODEL'), 'voice' => 0, 'voice_id' => null];
    $r['history'] = json_decode((string) $r['history'], true) ?: [];
    return $r;
}
function state_save(string $id, array $s): void {
    $st = db()->prepare('INSERT INTO wa_state (wa_id, history, model, voice, voice_id, updated)
        VALUES (?,?,?,?,?,NOW()) ON DUPLICATE KEY UPDATE history=VALUES(history), model=VALUES(model),
        voice=VALUES(voice), voice_id=VALUES(voice_id), updated=NOW()');
    $st->execute([$id, json_encode($s['history'], JSON_UNESCAPED_UNICODE), $s['model'], (int) $s['voice'], $s['voice_id']]);
}
function history_push(array &$s, string $role, string $text): void {
    $s['history'][] = ['role' => $role, 'content' => $text];
    $max = ((int) cfg('HISTORY_TURNS', 16)) * 2;
    if (count($s['history']) > $max) $s['history'] = array_slice($s['history'], -$max);
}
function is_dup(string $mid): bool {
    if ($mid === '') return false;
    $st = db()->prepare('INSERT IGNORE INTO wa_seen (mid, ts) VALUES (?,?)');
    $st->execute([$mid, time()]);
    $fresh = $st->rowCount() === 1;
    if (random_int(1, 50) === 1) {
        db()->prepare('DELETE FROM wa_seen WHERE ts < ?')->execute([time() - 86400]);
        db()->prepare('DELETE FROM wa_rate WHERE ts < ?')->execute([time() - 3600]);
    }
    return !$fresh;
}
function rate_ok(string $id): bool {
    $st = db()->prepare('SELECT COUNT(*) c FROM wa_rate WHERE wa_id=? AND ts>?');
    $st->execute([$id, time() - 600]);
    if ((int) $st->fetch()['c'] >= (int) cfg('RATE_LIMIT', 20)) return false;
    db()->prepare('INSERT INTO wa_rate (wa_id, ts) VALUES (?,?)')->execute([$id, time()]);
    return true;
}

function wa_format(string $md): string {
    $t = str_replace("\r\n", "\n", $md);
    $t = preg_replace('/```(\w*)\n([\s\S]*?)```/', "```\n$2\n```", $t) ?? $t;
    $t = preg_replace('/^#{1,6}\s+(.*)$/m', '*$1*', $t) ?? $t;
    $t = preg_replace('/\*\*(.+?)\*\*/', '*$1*', $t) ?? $t;
    $t = preg_replace('/__(.+?)__/', '_$1_', $t) ?? $t;
    $t = preg_replace('/^[-*]\s+/m', '• ', $t) ?? $t;
    $t = preg_replace('/`([^`\n]+)`/', '```$1```', $t) ?? $t;
    $t = preg_replace('/\[([^\]]+)\]\((https?:\/\/[^)]+)\)/', '$1 ($2)', $t) ?? $t;
    return trim($t);
}
function wa_split(string $text, int $limit = 3500): array {
    if (mb_strlen($text) <= $limit) return [$text];
    $parts = []; $rest = $text;
    while (mb_strlen($rest) > $limit) {
        $head = mb_substr($rest, 0, $limit);
        $cut = mb_strrpos($head, "\n\n");
        if ($cut === false) $cut = mb_strrpos($head, "\n");
        if ($cut === false) $cut = mb_strrpos($head, '. ');
        if ($cut === false) $cut = $limit;
        $parts[] = trim(mb_substr($rest, 0, $cut));
        $rest = trim(mb_substr($rest, $cut));
    }
    if ($rest !== '') $parts[] = $rest;
    return $parts;
}
function for_speech(string $text, int $max): string {
    $c = preg_replace('/```[\s\S]*?```/', ' ', $text) ?? $text;
    $c = str_replace(['*', '_', '`', '#', '>'], '', $c);
    $c = trim(preg_replace('/\s+/', ' ', str_replace('•', ',', $c)) ?? '');
    if (mb_strlen($c) <= $max) return $c;
    $cut = mb_strrpos(mb_substr($c, 0, $max), '. ');
    return trim($cut !== false ? mb_substr($c, 0, $cut + 1) : mb_substr($c, 0, $max));
}

function http_json(string $method, string $url, ?array $body, int $timeout = 60): array {
    $ch = curl_init($url);
    curl_setopt_array($ch, [
        CURLOPT_CUSTOMREQUEST => $method,
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_TIMEOUT => $timeout,
        CURLOPT_HTTPHEADER => ['Authorization: Bearer ' . cfg('VENICE_API_KEY'), 'Content-Type: application/json'],
        CURLOPT_POSTFIELDS => $body === null ? null : json_encode($body, JSON_UNESCAPED_UNICODE),
    ]);
    $raw = curl_exec($ch);
    $code = (int) curl_getinfo($ch, CURLINFO_HTTP_CODE);
    $err = curl_error($ch);
    curl_close($ch);
    if ($raw === false) throw new RuntimeException('cURL: ' . $err);
    return ['status' => $code, 'body' => (string) $raw];
}

function venice_chat(string $model, array $history, array $parts = []): string {
    $messages = [['role' => 'system', 'content' => (string) cfg('SYSTEM_PROMPT')]];
    foreach ($history as $h) $messages[] = $h;
    if ($parts) {
        $last = array_pop($messages);
        $content = [['type' => 'text', 'text' => (string) ($last['content'] ?: 'Sieh dir das an.')]];
        foreach ($parts as $p) $content[] = $p;
        $messages[] = ['role' => 'user', 'content' => $content];
    }
    $payload = [
        'model' => $model, 'messages' => $messages,
        'temperature' => (float) cfg('TEMPERATURE', 0.8),
        'max_completion_tokens' => (int) cfg('MAX_TOKENS', 1200),
        'venice_parameters' => [
            'strip_thinking_response' => true,
            'enable_web_search' => (string) cfg('WEB_SEARCH', 'auto'),
        ],
    ];
    for ($i = 0; $i < 3; $i++) {
        $r = http_json('POST', VENICE_BASE . '/chat/completions', $payload);
        if ($r['status'] === 200) {
            return (string) (json_decode($r['body'], true)['choices'][0]['message']['content'] ?? '');
        }
        if (in_array($r['status'], [429, 500, 503, 504], true) && $i < 2) { sleep(1); continue; }
        throw new RuntimeException('Venice ' . $r['status'] . ': ' . substr($r['body'], 0, 180));
    }
    throw new RuntimeException('Venice nicht erreichbar');
}

function venice_transcribe(string $bytes): string {
    $tmp = tempnam(sys_get_temp_dir(), 'stt');
    file_put_contents($tmp, $bytes);
    $ch = curl_init(VENICE_BASE . '/audio/transcriptions');
    curl_setopt_array($ch, [
        CURLOPT_RETURNTRANSFER => true, CURLOPT_TIMEOUT => 90,
        CURLOPT_HTTPHEADER => ['Authorization: Bearer ' . cfg('VENICE_API_KEY')],
        CURLOPT_POSTFIELDS => [
            'file' => new CURLFile($tmp, 'audio/ogg', 'voice.ogg'),
            'model' => (string) cfg('STT_MODEL'),
            'response_format' => 'json',
            'language' => (string) cfg('STT_LANGUAGE'),
        ],
    ]);
    $raw = curl_exec($ch);
    $code = (int) curl_getinfo($ch, CURLINFO_HTTP_CODE);
    curl_close($ch);
    @unlink($tmp);
    if ($raw === false || $code !== 200) throw new RuntimeException('STT ' . $code);
    return trim((string) (json_decode((string) $raw, true)['text'] ?? ''));
}

function venice_tts(string $text, string $voice): array {
    foreach (['opus', 'mp3'] as $fmt) {
        $ch = curl_init(VENICE_BASE . '/audio/speech');
        curl_setopt_array($ch, [
            CURLOPT_RETURNTRANSFER => true, CURLOPT_TIMEOUT => 60,
            CURLOPT_HTTPHEADER => ['Authorization: Bearer ' . cfg('VENICE_API_KEY'), 'Content-Type: application/json'],
            CURLOPT_POSTFIELDS => json_encode([
                'input' => $text, 'model' => (string) cfg('TTS_MODEL'), 'voice' => $voice,
                'language' => (string) cfg('TTS_LANGUAGE'), 'response_format' => $fmt,
            ], JSON_UNESCAPED_UNICODE),
        ]);
        $raw = curl_exec($ch);
        $code = (int) curl_getinfo($ch, CURLINFO_HTTP_CODE);
        curl_close($ch);
        if ($code === 200 && is_string($raw) && $raw !== '') {
            return ['bytes' => $raw, 'mime' => $fmt === 'opus' ? 'audio/ogg' : 'audio/mpeg'];
        }
    }
    throw new RuntimeException('TTS fehlgeschlagen');
}

function meta_url(string $path): string {
    return sprintf('%s/%s/%s/%s', META_BASE, cfg('META_API_VERSION', 'v23.0'), cfg('META_PHONE_ID'), $path);
}
function meta_call(string $path, array $payload): void {
    $ch = curl_init(meta_url($path));
    curl_setopt_array($ch, [
        CURLOPT_RETURNTRANSFER => true, CURLOPT_TIMEOUT => 30,
        CURLOPT_HTTPHEADER => ['Authorization: Bearer ' . cfg('META_ACCESS_TOKEN'), 'Content-Type: application/json'],
        CURLOPT_POSTFIELDS => json_encode($payload, JSON_UNESCAPED_UNICODE),
    ]);
    $raw = curl_exec($ch);
    if ((int) curl_getinfo($ch, CURLINFO_HTTP_CODE) >= 300) error_log('Meta: ' . substr((string) $raw, 0, 200));
    curl_close($ch);
}
function wa_send(string $to, string $body): void {
    meta_call('messages', ['messaging_product' => 'whatsapp', 'to' => $to, 'type' => 'text',
        'text' => ['body' => $body, 'preview_url' => false]]);
}
function wa_read(string $mid): void {
    meta_call('messages', ['messaging_product' => 'whatsapp', 'status' => 'read', 'message_id' => $mid]);
}
function wa_send_audio(string $to, string $bytes, string $mime): void {
    $tmp = tempnam(sys_get_temp_dir(), 'voice');
    file_put_contents($tmp, $bytes);
    $ch = curl_init(meta_url('media'));
    curl_setopt_array($ch, [
        CURLOPT_RETURNTRANSFER => true, CURLOPT_TIMEOUT => 60,
        CURLOPT_HTTPHEADER => ['Authorization: Bearer ' . cfg('META_ACCESS_TOKEN')],
        CURLOPT_POSTFIELDS => ['messaging_product' => 'whatsapp', 'type' => $mime,
            'file' => new CURLFile($tmp, $mime, 'voice.ogg')],
    ]);
    $raw = curl_exec($ch);
    $code = (int) curl_getinfo($ch, CURLINFO_HTTP_CODE);
    curl_close($ch);
    @unlink($tmp);
    if ($code !== 200) throw new RuntimeException('Upload ' . $code);
    $id = json_decode((string) $raw, true)['id'] ?? null;
    if (!$id) throw new RuntimeException('keine Media-ID');
    meta_call('messages', ['messaging_product' => 'whatsapp', 'to' => $to, 'type' => 'audio', 'audio' => ['id' => $id]]);
}
function wa_download(string $mediaId): array {
    $ch = curl_init(meta_url($mediaId));
    curl_setopt_array($ch, [CURLOPT_RETURNTRANSFER => true, CURLOPT_TIMEOUT => 30,
        CURLOPT_HTTPHEADER => ['Authorization: Bearer ' . cfg('META_ACCESS_TOKEN')]]);
    $meta = json_decode((string) curl_exec($ch), true);
    curl_close($ch);
    if (empty($meta['url'])) throw new RuntimeException('Media-URL fehlt');
    $ch = curl_init($meta['url']);
    curl_setopt_array($ch, [CURLOPT_RETURNTRANSFER => true, CURLOPT_TIMEOUT => 60,
        CURLOPT_HTTPHEADER => ['Authorization: Bearer ' . cfg('META_ACCESS_TOKEN')]]);
    $bytes = curl_exec($ch);
    $code = (int) curl_getinfo($ch, CURLINFO_HTTP_CODE);
    curl_close($ch);
    if ($code !== 200 || !is_string($bytes)) throw new RuntimeException('Download ' . $code);
    return ['bytes' => $bytes, 'mime' => (string) ($meta['mime_type'] ?? 'application/octet-stream'),
        'filename' => (string) ($meta['filename'] ?? 'datei')];
}
function sig_ok(string $raw): bool {
    $s = (string) cfg('META_APP_SECRET');
    if ($s === '') return true;
    $sig = $_SERVER['HTTP_X_HUB_SIGNATURE_256'] ?? '';
    if (!str_starts_with($sig, 'sha256=')) return false;
    return hash_equals('sha256=' . hash_hmac('sha256', $raw, $s), $sig);
}
function to_png(string $bytes): ?string {
    if (!function_exists('imagecreatefromstring')) return null;
    $img = @imagecreatefromstring($bytes);
    if (!$img) return null;
    ob_start(); imagepng($img); $out = ob_get_clean(); imagedestroy($img);
    return $out ?: null;
}

// ================= Routing =================
$action = (string) ($_GET['action'] ?? 'webhook');
$method = $_SERVER['REQUEST_METHOD'] ?? 'GET';

if ($method === 'GET' && isset($_GET['hub_mode'])) {
    $tok = (string) ($_GET['hub_verify_token'] ?? '');
    if ($_GET['hub_mode'] === 'subscribe' && hash_equals((string) cfg('META_VERIFY_TOKEN'), $tok)) {
        echo (string) ($_GET['hub_challenge'] ?? '');
        exit;
    }
    http_response_code(403); exit('verify fehlgeschlagen');
}

if ($action === 'bootstrap') json_out(['bootstrap' => $BOOTSTRAP]);

if ($action === 'check') {
    $r = [
        'php' => PHP_VERSION,
        'php_ok' => version_compare(PHP_VERSION, '8.1', '>='),
        'ext' => [], 'db' => false, 'db_error' => null, 'venice' => 0, 'writable' => is_writable(ROOT),
    ];
    foreach (['curl', 'pdo_mysql', 'mbstring', 'gd', 'json', 'openssl'] as $e) $r['ext'][$e] = extension_loaded($e);
    try { db()->query('SELECT 1'); $r['db'] = true; } catch (Throwable $e) { $r['db_error'] = $e->getMessage(); }
    if (cfg('VENICE_API_KEY')) {
        try { $r['venice'] = http_json('GET', VENICE_BASE . '/models?type=text', null, 20)['status']; } catch (Throwable $e) {}
    }
    json_out($r);
}

if ($action === 'config') {
    need_admin();
    $safe = $CFG;
    foreach (['VENICE_API_KEY', 'META_ACCESS_TOKEN', 'META_APP_SECRET', 'DB_PASS', 'ADMIN_TOKEN'] as $k) {
        if (!empty($safe[$k])) $safe[$k . '_set'] = true;
    }
    json_out($safe);
}

if ($action === 'save' && $method === 'POST') {
    need_admin();
    $in = json_decode((string) file_get_contents('php://input'), true);
    if (!is_array($in)) json_out(['error' => 'json'], 400);
    $keep = ['ADMIN_TOKEN', 'DB_PASS', 'VENICE_API_KEY', 'META_ACCESS_TOKEN', 'META_APP_SECRET'];
    foreach ($keep as $k) {
        if (empty($in[$k]) && !empty($CFG[$k])) $in[$k] = $CFG[$k];
    }
    if (empty($in['ADMIN_TOKEN'])) $in['ADMIN_TOKEN'] = bin2hex(random_bytes(12));
    if (empty($in['META_VERIFY_TOKEN'])) $in['META_VERIFY_TOKEN'] = bin2hex(random_bytes(12));
    $in['BASE_PATH'] = '/' . trim((string) ($in['BASE_PATH'] ?? '/veniceai'), '/');
    file_put_contents(CFG_FILE, json_encode($in, JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES));
    @chmod(CFG_FILE, 0600);
    json_out(['saved' => true, 'token' => $in['ADMIN_TOKEN'], 'verify' => $in['META_VERIFY_TOKEN']]);
}

if ($action === 'install' && $method === 'POST') {
    need_admin();
    $sql = <<<'SQL'
CREATE TABLE IF NOT EXISTS wa_state (
  wa_id VARCHAR(32) PRIMARY KEY, history LONGTEXT NOT NULL, model VARCHAR(128) NOT NULL,
  voice TINYINT(1) NOT NULL DEFAULT 0, voice_id VARCHAR(128) NULL, updated DATETIME NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
CREATE TABLE IF NOT EXISTS wa_seen (mid VARCHAR(128) PRIMARY KEY, ts INT NOT NULL) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
CREATE TABLE IF NOT EXISTS wa_rate (wa_id VARCHAR(32) NOT NULL, ts INT NOT NULL, KEY idx_rate (wa_id, ts)) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
SQL;
    foreach (array_filter(array_map('trim', explode(';', $sql))) as $stmt) db()->exec($stmt);
    json_out(['installed' => true]);
}

if ($action === 'test' && $method === 'POST') {
    need_admin();
    $in = json_decode((string) file_get_contents('php://input'), true);
    $prompt = (string) ($in['prompt'] ?? 'Sag kurz hallo.');
    try {
        $answer = venice_chat((string) cfg('VENICE_MODEL'), [['role' => 'user', 'content' => $prompt]]);
        json_out(['answer' => $answer]);
    } catch (Throwable $e) {
        json_out(['error' => $e->getMessage()], 502);
    }
}

if ($action === 'status') {
    need_admin();
    $s = db()->query('SELECT COUNT(*) n, MAX(updated) last FROM wa_state')->fetch();
    $u = db()->query('SELECT wa_id, model, voice, updated, LENGTH(history) len FROM wa_state ORDER BY updated DESC LIMIT 20')->fetchAll();
    json_out(['users' => (int) $s['n'], 'last' => $s['last'], 'rows' => $u]);
}

// ================= Webhook =================
$raw = file_get_contents('php://input') ?: '';
$body = json_decode($raw, true);
if (!is_array($body)) { http_response_code(200); exit; }
if (!sig_ok($raw)) { http_response_code(401); exit; }

http_response_code(200);
if (function_exists('fastcgi_finish_request')) fastcgi_finish_request();
else { ignore_user_abort(true); set_time_limit(120); }

$msg = $body['entry'][0]['changes'][0]['value']['messages'][0] ?? null;
if (!$msg) exit;

$from = (string) $msg['from'];
$mid = (string) ($msg['id'] ?? '');
$text = trim((string) ($msg['text']['body'] ?? $msg['image']['caption'] ?? $msg['video']['caption'] ?? $msg['document']['caption'] ?? ''));

if (is_dup($mid)) exit;
$allow = allowed_senders();
if ($allow && !in_array($from, $allow, true)) { wa_send($from, 'Nicht freigeschaltet.'); exit; }
if (!rate_ok($from)) { wa_send($from, 'Kurz Pause – zu viele Nachrichten.'); exit; }

wa_read($mid);
$state = state_get($from);

$help = "*Befehle*\n/neu – Verlauf löschen\n/modell <id> – Modell wechseln\n/modelle – Modelle\n"
      . "/stimme an|aus – Sprachantworten\n/stimme <voice> – Stimme setzen\n/hilfe – Übersicht\n\n"
      . "Senden: Text, Sprachnachricht, Foto, Video, PDF, Sticker, Standort, Kontakt.";

if ($text === '/hilfe' || $text === '/start') { wa_send($from, $help); exit; }
if ($text === '/neu' || $text === '/reset') { $state['history'] = []; state_save($from, $state); wa_send($from, 'Verlauf gelöscht.'); exit; }
if (str_starts_with($text, '/modell ')) { $state['model'] = trim(substr($text, 8)); state_save($from, $state); wa_send($from, 'Modell: ' . $state['model']); exit; }
if ($text === '/modelle') {
    $ids = array_slice(array_map(fn($m) => '• ' . $m['id'], json_decode(http_json('GET', VENICE_BASE . '/models?type=text', null, 30)['body'], true)['data'] ?? []), 0, 40);
    wa_send($from, mb_substr(wa_format(implode("\n", $ids)), 0, 3500)); exit;
}
if ($text === '/stimme an' || $text === '/stimme aus') {
    $state['voice'] = $text === '/stimme an' ? 1 : 0; state_save($from, $state);
    wa_send($from, $text === '/stimme an' ? 'Sprachantworten an.' : 'Sprachantworten aus.'); exit;
}
if (str_starts_with($text, '/stimme ')) {
    $state['voice_id'] = trim(substr($text, 8)); $state['voice'] = 1; state_save($from, $state);
    wa_send($from, 'Stimme: ' . $state['voice_id']); exit;
}

$parts = []; $notes = [];
$list = [];
foreach (['image', 'audio', 'video', 'sticker', 'document'] as $t) {
    if (!empty($msg[$t]['id'])) $list[] = ['type' => $t, 'id' => $msg[$t]['id']];
}
foreach (array_slice($list, 0, 3) as $item) {
    try {
        $f = wa_download($item['id']);
        if (strlen($f['bytes']) > media_max()) { $notes[] = '(' . $item['type'] . ' zu groß)'; continue; }
        if ($item['type'] === 'image' || $item['type'] === 'sticker') {
            $png = to_png($f['bytes']);
            $parts[] = ['type' => 'image_url', 'image_url' => [
                'url' => 'data:' . ($png ? 'image/png' : $f['mime']) . ';base64,' . base64_encode($png ?? $f['bytes']),
                'detail' => 'auto']];
            $notes[] = '[Bild]';
        } elseif ($item['type'] === 'audio') {
            $t = venice_transcribe($f['bytes']);
            if ($t !== '') $notes[] = '[Sprachnachricht] ' . $t;
        } elseif ($item['type'] === 'video') {
            $parts[] = ['type' => 'video_url', 'video_url' => [
                'url' => 'data:' . $f['mime'] . ';base64,' . base64_encode($f['bytes'])]];
            $notes[] = '[Video]';
        } elseif ($item['type'] === 'document') {
            $parts[] = ['type' => 'file', 'file' => ['filename' => $f['filename'],
                'file_data' => 'data:' . $f['mime'] . ';base64,' . base64_encode($f['bytes'])]];
            $notes[] = '[Dokument ' . $f['filename'] . ']';
        }
    } catch (Throwable $e) { $notes[] = '(' . $item['type'] . ': ' . $e->getMessage() . ')'; }
}
if (!empty($msg['location'])) {
    $notes[] = sprintf('Standort: %s, %s', $msg['location']['latitude'], $msg['location']['longitude']);
}
if (!empty($msg['contacts'][0])) $notes[] = 'Kontakt: ' . ($msg['contacts'][0]['name']['formatted_name'] ?? 'unbekannt');

$userText = trim(implode("\n", array_filter(array_merge([$text], $notes))));
if ($userText === '' && !$parts) { wa_send($from, 'Text, Bild, Sprachnachricht oder /hilfe.'); exit; }

history_push($state, 'user', $userText !== '' ? $userText : '[Anhang]');
try { $answer = venice_chat($state['model'], $state['history'], $parts); }
catch (Throwable $e) { error_log('chat: ' . $e->getMessage()); wa_send($from, 'Fehler: ' . $e->getMessage()); exit; }

history_push($state, 'assistant', $answer);
state_save($from, $state);

if ((int) $state['voice'] === 1) {
    try {
        $a = venice_tts(for_speech($answer, (int) cfg('TTS_MAX_CHARS', 1200)), $state['voice_id'] ?: (string) cfg('TTS_VOICE'));
        wa_send_audio($from, $a['bytes'], $a['mime']);
        exit;
    } catch (Throwable $e) { error_log('tts: ' . $e->getMessage()); }
}

foreach (wa_split(wa_format($answer)) as $chunk) { wa_send($from, $chunk); usleep(300000); }
```

### `index.html`
```html
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>VeniceAI auf WhatsApp – Einrichtung</title>
<link rel="stylesheet" href="assets/app.css">
</head>
<body>
<header>
  <h1>VeniceAI auf WhatsApp</h1>
  <p class="sub">Einrichtung für <code>leops4.unaux.com/veniceai</code></p>
  <div id="pill" class="pill">wird geprüft …</div>
</header>

<main>
<section id="s1">
  <h2>1. Systemprüfung</h2>
  <p class="hint">Alles muss grün sein. Rot heißt: Hoster-Einstellung fehlt, dann weiter unten der Hinweis.</p>
  <button id="runCheck">Prüfung starten</button>
  <pre id="checkOut" class="out"></pre>
</section>

<section id="s2">
  <h2>2. Zugangsdaten</h2>
  <p class="hint">Venice-Key von <a href="https://venice.ai/settings/api" target="_blank" rel="noreferrer">venice.ai/settings/api</a>. Meta-Daten aus deiner App unter <em>WhatsApp → API-Setup</em>.</p>
  <div class="grid">
    <label>Admin-Token <input id="ADMIN_TOKEN" placeholder="leer = automatisch"></label>
    <label>DB-Host <input id="DB_HOST" value="localhost"></label>
    <label>DB-Name <input id="DB_NAME"></label>
    <label>DB-Benutzer <input id="DB_USER"></label>
    <label>DB-Passwort <input id="DB_PASS" type="password"></label>
    <label>Venice-API-Key <input id="VENICE_API_KEY" type="password"></label>
    <label>Modell <input id="VENICE_MODEL" value="venice-uncensored-1-2"></label>
    <label>Meta Verify-Token <input id="META_VERIFY_TOKEN" placeholder="leer = automatisch"></label>
    <label>Meta App Secret <input id="META_APP_SECRET" type="password"></label>
    <label>Meta Access Token <input id="META_ACCESS_TOKEN" type="password"></label>
    <label>Meta Phone Number ID <input id="META_PHONE_ID"></label>
    <label>Erlaubte Nummern <input id="ALLOWED_NUMBERS" placeholder="4915112345678,4917698765432"></label>
  </div>
  <button id="save">Speichern</button>
  <pre id="saveOut" class="out"></pre>
</section>

<section id="s3">
  <h2>3. Datenbank anlegen</h2>
  <button id="install">Tabellen erstellen</button>
  <pre id="installOut" class="out"></pre>
</section>

<section id="s4">
  <h2>4. Webhook bei Meta</h2>
  <p class="hint">Diese Werte in der Meta-App unter <em>WhatsApp → Configuration</em> eintragen und auf <code>messages</code> abonnieren.</p>
  <label>Callback-URL <span class="copyrow"><input id="cbUrl" readonly><button class="mini" data-copy="cbUrl">kopieren</button></span></label>
  <label>Verify-Token <span class="copyrow"><input id="vToken" readonly><button class="mini" data-copy="vToken">kopieren</button></span></label>
</section>

<section id="s5">
  <h2>5. Test</h2>
  <p class="hint">Geht direkt gegen die Venice-API. Kommt hier eine Antwort, läuft der Kern.</p>
  <label>Prompt <input id="testPrompt" value="Sag in einem Satz hallo."></label>
  <button id="runTest">Senden</button>
  <pre id="testOut" class="out"></pre>
</section>

<section id="s6">
  <h2>6. WhatsApp öffnen</h2>
  <ol>
    <li>In der Meta-App unter <em>WhatsApp → API-Setup</em> deine eigene Nummer als Empfänger hinzufügen und bestätigen.</li>
    <li>Die Testnummer aus demselben Bereich in WhatsApp speichern.</li>
    <li>Der Testnummer <code>/hilfe</code> schreiben.</li>
    <li>Für Sprachantworten: <code>/stimme an</code>.</li>
  </ol>
  <p class="hint">Ohne bestätigte Empfängernummer antwortet Meta mit Fehler 131030.</p>
</section>

<section id="s7">
  <h2>7. Befehle</h2>
  <table>
    <tr><td><code>/hilfe</code></td><td>Übersicht</td></tr>
    <tr><td><code>/neu</code></td><td>Verlauf löschen</td></tr>
    <tr><td><code>/modell &lt;id&gt;</code></td><td>Modell wechseln</td></tr>
    <tr><td><code>/modelle</code></td><td>Modelle auflisten</td></tr>
    <tr><td><code>/stimme an|aus</code></td><td>Sprachantworten</td></tr>
    <tr><td><code>/stimme &lt;voice&gt;</code></td><td>Stimme setzen</td></tr>
  </table>
</section>
</main>

<footer>
  <a href="api.php" target="_blank">api.php</a> ·
  <a href="README.txt" target="_blank">README</a>
</footer>

<script src="assets/app.js"></script>
</body>
</html>
```

### `assets/app.css`
```css
:root { color-scheme: dark; }
* { box-sizing: border-box; }
body {
  margin: 0; padding: 0 20px 60px;
  font: 15px/1.55 system-ui, -apple-system, Segoe UI, sans-serif;
  background: #0e1217; color: #e8e6e0;
}
header { padding: 32px 0 8px; max-width: 760px; margin: 0 auto; }
h1 { margin: 0; font-size: 26px; letter-spacing: -.02em; }
h2 { font-size: 17px; margin: 0 0 8px; }
.sub { color: #8a949c; margin: 4px 0 12px; font-size: 13px; }
.pill {
  display: inline-block; padding: 4px 12px; border-radius: 999px;
  background: #1b2530; color: #8a949c; font-size: 12px;
}
.pill.ok { background: #12351f; color: #55d188; }
.pill.bad { background: #3a1a1a; color: #f07a7a; }
main { max-width: 760px; margin: 0 auto; }
section {
  background: #141a21; border: 1px solid #222c36; border-radius: 12px;
  padding: 18px 20px; margin: 14px 0;
}
.hint { color: #8a949c; font-size: 13px; margin: 0 0 12px; }
a { color: #6fb0ea; }
code { background: #1b2530; padding: 1px 5px; border-radius: 4px; font-size: 13px; }
label { display: block; margin: 0 0 10px; font-size: 13px; color: #b9c2ca; }
input {
  display: block; width: 100%; margin-top: 4px; padding: 9px 11px;
  background: #0e1217; color: #e8e6e0; border: 1px solid #2a3540; border-radius: 8px;
  font: inherit;
}
input[readonly] { color: #8a949c; }
.grid { display: grid; grid-template-columns: 1fr 1fr; gap: 0 14px; }
@media (max-width: 640px) { .grid { grid-template-columns: 1fr; } }
button {
  padding: 9px 16px; border: 0; border-radius: 8px; background: #1f6fb2;
  color: #fff; font: inherit; font-weight: 600; cursor: pointer;
}
button:hover { background: #2a83cc; }
button.mini { padding: 4px 10px; font-size: 12px; font-weight: 500; }
.copyrow { display: flex; gap: 8px; align-items: center; }
.copyrow input { margin: 0; }
.out {
  white-space: pre-wrap; word-break: break-word; font-size: 12.5px;
  background: #0b0f13; border: 1px solid #222c36; border-radius: 8px;
  padding: 10px 12px; margin: 12px 0 0; min-height: 0; color: #b9c2ca;
}
.out:empty { display: none; }
table { border-collapse: collapse; width: 100%; font-size: 13px; }
td { padding: 5px 8px; border-bottom: 1px solid #222c36; }
td:first-child { width: 190px; }
footer { max-width: 760px; margin: 28px auto 0; font-size: 13px; color: #6c757d; }
```

### `assets/app.js`
```js
const $ = (id) => document.getElementById(id);
const api = (action) => `api.php?action=${action}`;

let token = localStorage.getItem('vtoken') || '';

function withToken(url) {
  return token ? `${url}&t=${encodeURIComponent(token)}` : url;
}

async function call(action, body, method = 'POST') {
  const res = await fetch(withToken(api(action)), {
    method,
    headers: body ? { 'Content-Type': 'application/json' } : {},
    body: body ? JSON.stringify(body) : undefined,
  });
  const data = await res.json().catch(() => ({}));
  if (res.status === 403) throw new Error('Admin-Token fehlt oder falsch');
  return data;
}

function show(el, data) {
  el.textContent = typeof data === 'string' ? data : JSON.stringify(data, null, 2);
}

async function runCheck() {
  const out = $('checkOut');
  show(out, 'prüfe …');
  const r = await call('check', null, 'GET');

  const lines = [
    [r.php_ok, `PHP ${r.php}`],
    ...Object.entries(r.ext).map(([k, v]) => [v, `Extension ${k}`]),
    [r.db, r.db ? 'Datenbank' : `Datenbank: ${r.db_error || 'Fehler'}`],
    [r.venice === 200, `Venice-API (HTTP ${r.venice || '-'})`],
    [r.writable, 'Ordner beschreibbar (config.json)'],
  ];
  show(out, lines.map(([ok, text]) => `${ok ? 'OK  ' : 'FAIL'} ${text}`).join('\n'));

  const allOk = lines.every(([ok]) => ok);
  const pill = $('pill');
  pill.textContent = allOk ? 'System bereit' : 'Probleme gefunden';
  pill.className = 'pill ' + (allOk ? 'ok' : 'bad');
}

const FIELDS = ['ADMIN_TOKEN', 'DB_HOST', 'DB_NAME', 'DB_USER', 'DB_PASS', 'VENICE_API_KEY',
  'VENICE_MODEL', 'META_VERIFY_TOKEN', 'META_APP_SECRET', 'META_ACCESS_TOKEN',
  'META_PHONE_ID', 'ALLOWED_NUMBERS'];

async function save() {
  const out = $('saveOut');
  const body = {};
  for (const f of FIELDS) body[f] = $(f).value.trim();

  show(out, 'speichere …');
  try {
    const r = await call('save', body);
    token = r.token;
    localStorage.setItem('vtoken', token);
    $('ADMIN_TOKEN').value = token;
    $('vToken').value = r.verify;
    $('cbUrl').value = location.origin + location.pathname.replace(/index\.html$/, '') + 'api.php';
    show(out, `Gespeichert.\nAdmin-Token: ${r.token}\n\nMerke ihn dir – ohne ihn kommst du hier nicht mehr rein.`);
    await loadConfig();
  } catch (e) {
    show(out, e.message);
  }
}

async function install() {
  const out = $('installOut');
  show(out, 'lege an …');
  try {
    await call('install', {});
    show(out, 'Tabellen erstellt.');
  } catch (e) {
    show(out, e.message);
  }
}

async function runTest() {
  const out = $('testOut');
  show(out, 'frage …');
  try {
    const r = await call('test', { prompt: $('testPrompt').value });
    show(out, r.error ? 'Fehler: ' + r.error : r.answer);
  } catch (e) {
    show(out, e.message);
  }
}

async function loadConfig() {
  try {
    const c = await call('config', null, 'GET');
    for (const f of FIELDS) {
      if (c[f + '_set']) { $(f).value = ''; $(f).placeholder = 'gesetzt – leer lassen'; }
      else if (c[f] !== undefined && c[f] !== null) $(f).value = c[f];
    }
    if (c.META_VERIFY_TOKEN) $('vToken').value = c.META_VERIFY_TOKEN;
    if (c.META_VERIFY_TOKEN === undefined && !token) $('vToken').value = '';
  } catch { /* Bootstrap */ }
}

$('runCheck').onclick = runCheck;
$('save').onclick = save;
$('install').onclick = install;
$('runTest').onclick = runTest;

document.querySelectorAll('[data-copy]').forEach((b) => {
  b.onclick = () => {
    const el = $(b.dataset.copy);
    el.select();
    navigator.clipboard?.writeText(el.value);
    b.textContent = 'kopiert';
    setTimeout(() => (b.textContent = 'kopieren'), 1200);
  };
});

$('cbUrl').value = location.origin + location.pathname.replace(/index\.html$/, '') + 'api.php';
if (token) $('ADMIN_TOKEN').value = token;
loadConfig();
```

### `README.txt`
```
VENICE AI AUF WHATSAPP — KURZANLEITUNG
======================================

1.  Ordner /veniceai/ per FTP hochladen.
2.  MySQL-Datenbank im Control Panel anlegen.
3.  https://leops4.unaux.com/veniceai/ oeffnen.
4.  Schritt 1: Pruefung. Alles muss OK sein.
5.  Schritt 2: Daten eintragen, speichern. Token notieren.
6.  Schritt 3: Tabellen erstellen.
7.  Schritt 4: URL + Verify-Token bei Meta eintragen.
8.  Nummer in der Meta-App als Empfaenger bestaetigen.
9.  Testnummer in WhatsApp speichern, "/hilfe" senden.

WEBHOOK-URL
   https://leops4.unaux.com/veniceai/api.php

DATEIEN
   index.html    Einrichtung (oeffentlich, ohne Token nur lesbar)
   api.php       Webhook + Assistent
   config.json   wird vom Assistenten erzeugt, gesperrt
   assets/       Stil und Logik

WICHTIG
   config.json niemals oeffentlich, enthaelt alle Keys.
   ADMIN_TOKEN verlieren = config.json loeschen und neu einrichten.
```

---

## Ablauf, den du gehst

1. Ordner `veniceai` per FTP nach `htdocs/` hochladen, Rechte 755 für Ordner, 644 für Dateien.
2. Im Control Panel: MySQL-Datenbank + Benutzer anlegen. SSL für `leops4.unaux.com` aktivieren.
3. `https://leops4.unaux.com/veniceai/` öffnen.
4. **Prüfung starten** — PHP-Version, Extensions, DB, ausgehendes cURL, Schreibrechte. Alles muss grün sein.
5. Daten eintragen und speichern. Der Assistent erzeugt Admin-Token und Verify-Token selbst.
6. **Tabellen erstellen**.
7. Callback-URL und Verify-Token kopieren und in der Meta-App unter *WhatsApp → Configuration* eintragen, `messages` abonnieren.
8. Deine Nummer in der Meta-App als Empfänger bestätigen, Testnummer in WhatsApp speichern.
9. `/hilfe` senden — der Bot antwortet.

## VeniceAI auf WhatsApp erreichen

Es gibt keinen öffentlichen Venice-Account, an den du schreiben kannst. Du betreibst deinen eigenen Zugang:

1. **Venice-API-Key** auf [venice.ai/settings/api](https://venice.ai/settings/api) erzeugen. Der Key ist der Zugang, das WhatsApp-Gateway ist nur die Türklinke.
2. **Meta-App** auf [developers.facebook.com](https://developers.facebook.com) anlegen, Produkt WhatsApp hinzufügen. Dort bekommst du Testnummer, `Phone Number ID` und ein temporäres Token.
3. **Webhook** wie oben verbinden. Die Testphase erlaubt fünf bestätigte Empfängernummern — für dich selbst reicht das dauerhaft.
4. **Schreiben** an die Testnummer: `/hilfe`, dann normale Nachrichten, Fotos, Sprachnachrichten, PDFs.
5. **Sprachantworten** mit `/stimme an`. `/stimme Emma` setzt die Stimme, `/stimme aus` schaltet zurück auf Text.

## Grenzen

- **Das temporäre Meta-Token läuft nach 24 Stunden ab.** Für Dauerbetrieb im Business-Panel ein System-User-Token erzeugen und in `config.json` unter `META_ACCESS_TOKEN` ersetzen — der Assistent überschreibt vorhandene Secrets nicht mit leeren Feldern.
- **Freies Hosting ist langsam.** Wenn Antworten über zehn Sekunden brauchen, stellt Meta neu zu; die Dedupe-Tabelle verhindert Doppelantworten. `fastcgi_finish_request()` fehlt unter Apache-mod_php, dann greift der Fallback.
- **`config.json` enthält alles.** Per `.htaccess` gesperrt, trotzdem: nicht weitergeben. Token weg → Datei löschen, Assistent neu durchlaufen.
- **`/veniceai/` ist öffentlich einsehbar.** Der Assistent zeigt ohne Token keine Secrets, aber die Oberfläche selbst ist sichtbar. Wenn dich das stört, setz später ein Passwort davor.
- **Kosten** entstehen pro Nachricht bei Meta (Conversation) und bei Venice (Token). Testphase ist kostenlos, danach Cent-Beträge.