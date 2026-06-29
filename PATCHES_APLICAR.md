# 🔍 Auditoria Completa — Projeto LandsMC
> Staff Engineer Review · Java 21 · Paper/PandaSpigot · MongoDB · Redis · Arquitetura Distribuída

---

## Índice de Problemas

| # | Severidade | Categoria | Arquivo Principal |
|---|---|---|---|
| 1 | 🔴 CRÍTICO | Credenciais Hardcoded — Redis | `RedisDatabase.java` |
| 2 | 🔴 CRÍTICO | Token Discord Hardcoded | `ProxyEngine.java` |
| 3 | 🔴 CRÍTICO | StackOverflow — Redis Reconnect Recursivo | `RedisListener.java` |
| 4 | 🔴 CRÍTICO | NPE — PAYMENT_CANCELLED sem null-check | `RedisListener.java` (Bukkit) |
| 5 | 🔴 CRÍTICO | ConcurrentModificationException — UpdateListener cooldown | `UpdateListener.java` |
| 6 | 🔴 CRÍTICO | ConcurrentModificationException — HologramListener remove dentro de iteração | `HologramListener.java` |
| 7 | 🔴 CRÍTICO | ConcurrentModificationException — HologramManager.removeClients | `HologramManager.java` |
| 8 | 🔴 CRÍTICO | ArrayIndexOutOfBoundsException — Sidebar.randomColor | `Sidebar.java` |
| 9 | 🔴 CRÍTICO | UUID Errado para Piratas — toUpperCase em vez de lowercase | `AccountListener.java` (Proxy) |
| 10 | 🔴 CRÍTICO | Race Condition — `static int npcCount++` sem sincronização | `Npc.java` |
| 11 | 🔴 CRÍTICO | Colisão de IDs — `Integer.parseInt(generateNumberCode(5))` | `HologramManager.java` |
| 12 | 🟠 ALTO | Bug lógico — UpdateType MINUTE/HOUR nunca acionado | `AsyncUpdateTask.java` / `SyncUpdateTask.java` |
| 13 | 🟠 ALTO | Bug lógico — `hasCooldown` remove cooldown errado e tem ConcurrentModification | `CooldownManager.java` |
| 14 | 🟠 ALTO | Login bloqueante na Main Thread do Proxy | `AccountListener.java` (Proxy) |
| 15 | 🟠 ALTO | `Jedis.KEYS` com O(N) — bloqueia Redis em produção | `RedisDatabase.java` |
| 16 | 🟠 ALTO | Memory Leak — ExecutorService não é fechado | `AccountListener.java` (Proxy) |
| 17 | 🟠 ALTO | Inventário reaberto em loop — `allowClose = false` dispara novo close | `MenuListener.java` |
| 18 | 🟠 ALTO | `UserModel.map` — `HashMap` com `synchronizedMap` não é suficiente | `UserModel.java` |
| 19 | 🟠 ALTO | `User` do Auth criado mas não armazenado em nenhum mapa | `UserListener.java` (Auth) |
| 20 | 🟠 ALTO | `MinecraftAccountService.getSkinTexture` bloqueando Main Thread no join | `AccountListener.java` (Bukkit) |
| 21 | 🟡 MÉDIO | GC Pressure — `new ArrayList<>()` em `loadAll` Redis dentro de loop | `RedisDatabase.java` |
| 22 | 🟡 MÉDIO | `Sidebar` não thread-safe (`List<SidebarRow> rows`) | `Sidebar.java` |
| 23 | 🟡 MÉDIO | `Hologram.viewers` usa `HashSet` não thread-safe | `Hologram.java` |
| 24 | 🟡 MÉDIO | `Npc.viewers` usa `HashSet` não thread-safe | `Npc.java` |
| 25 | 🟡 MÉDIO | `ACCOUNT_TELEPORT_REQUEST` — mensagem com nome errado | `RedisListener.java` (Bukkit) |
| 26 | 🟡 MÉDIO | `VanishHandler` — CopyOnWriteArraySet guardando `Player` (memory leak) | `VanishHandler.java` |
| 27 | 🟡 MÉDIO | `HologramManager.spawnClient` sem verificação de ID duplicado | `HologramManager.java` |
| 28 | 🟡 MÉDIO | `RedisDatabase.save()` faz check `exists` + `hmset` sem atomicidade | `RedisDatabase.java` |
| 29 | 🟡 MÉDIO | `AsyncPlayerPreLoginEvent` bloqueante (MongoDB) sem executor separado | `AccountListener.java` (Bukkit) |
| 30 | 🟡 MÉDIO | `System.out.println` em código de produção | `RedisListener.java` (Bukkit) + `ServerListener.java` |
| 31 | 🟡 MÉDIO | `Menu.contents` usa `HashMap` — pode causar problema em atualizações async | `Menu.java` |
| 32 | 🟢 BAIXO | `randomColor` reutiliza cores — scoreboard com entradas duplicadas | `Sidebar.java` |
| 33 | 🟢 BAIXO | `TaskManager.tasks` é `ArrayList` não thread-safe | `TaskManager.java` |
| 34 | 🟢 BAIXO | Código morto: `executor` declarado em `AccountListener` (Proxy) mas nunca usado | `AccountListener.java` (Proxy) |
| 35 | 🟢 BAIXO | `Menu.page()` — variável `last` declarada mas nunca usada após o loop | `Menu.java` |
| 36 | 🟢 BAIXO | `VanishHandler.handle` — `GameMode.CREATIVE` via scheduler atrasado | `VanishHandler.java` |

---

## 🔴 CRÍTICOS

---

### Bug #1 — Credenciais Redis Hardcoded em Código-Fonte
**Arquivo:** `engine/src/main/java/br/lands/dev/engine/backend/database/type/redis/RedisDatabase.java`  
**Linha:** ~34–37

**Problema:** IP e senha do Redis de produção estão literalmente escritos no código. Qualquer pessoa com acesso ao repositório tem acesso total ao Redis.

```java
// ❌ ATUAL — NUNCA faça isso
: DatabaseCredentials.builder()
    .host("198.1.195.167")
    .port(6379)
    .password("lands_sql192354")
    .build());
```

**Correção:** Mova para variável de ambiente ou arquivo de configuração externo.

```java
// ✅ CORRETO
public RedisDatabase(boolean local) {
    this(local
        ? DatabaseCredentials.builder()
            .host("127.0.0.1")
            .port(6379)
            .build()
        : DatabaseCredentials.builder()
            .host(System.getenv("REDIS_HOST"))
            .port(Integer.parseInt(System.getenv().getOrDefault("REDIS_PORT", "6379")))
            .password(System.getenv("REDIS_PASSWORD"))
            .build());
}
```
Adicione ao ambiente do servidor: `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`.

---

### Bug #2 — Token do Bot Discord Hardcoded
**Arquivo:** `engine/proxy/src/main/java/br/lands/dev/engine/proxy/ProxyEngine.java`  
**Linha:** ~50

**Problema:** Token do Discord Bot exposto no código-fonte. Qualquer commit público ou vazamento de código compromete o bot permanentemente.

```java
// ❌ ATUAL
discord = new ProxyDiscord("MTM5NTYzMDUzOTg2MzQ5NDcyNw.GKSuKG.gYazN8vcv35jcqvlUf2uxQtnC0NK5lvAjQGqXc");
```

**Correção:**
```java
// ✅ CORRETO
String token = System.getenv("DISCORD_BOT_TOKEN");
if (token == null || token.isBlank()) {
    getLogger().warning("DISCORD_BOT_TOKEN não configurado. Bot não será iniciado.");
    return;
}
discord = new ProxyDiscord(token);
```

---

### Bug #3 — StackOverflowError: Redis Reconnect Recursivo
**Arquivo:** `engine/src/main/java/br/lands/dev/engine/backend/database/type/redis/listener/RedisListener.java`  
**Linha:** ~38–41

**Problema:** Quando a conexão Redis cai, o `catch` chama `load()` recursivamente sem limite de profundidade. Em cenários de instabilidade prolongada, isso causa `StackOverflowError` e derruba a JVM.

```java
// ❌ ATUAL — recursão infinita
} catch (Exception e) {
    Engine.getLogger().log(Level.SEVERE, "...", e);
    try { pubSub.unsubscribe(); } catch (Exception ignored) {}
    load(); // RECURSIVO SEM FIM
}
```

**Correção com backoff exponencial:**
```java
// ✅ CORRETO
private int reconnectAttempts = 0;
private static final int MAX_RECONNECT_ATTEMPTS = 10;

public void load() {
    try (Jedis jedis = redis.getPool().getResource()) {
        reconnectAttempts = 0; // reset on success
        jedis.subscribe(pubSub, channels.toArray(new String[0]));
    } catch (Exception e) {
        Engine.getLogger().log(Level.SEVERE, "Erro nos canais do Redis. Tentativa " + reconnectAttempts, e);

        if (reconnectAttempts >= MAX_RECONNECT_ATTEMPTS) {
            Engine.getLogger().severe("Máximo de reconexões Redis atingido. Desistindo.");
            return;
        }

        try { pubSub.unsubscribe(); } catch (Exception ignored) {}

        long delay = Math.min(1000L * (1L << reconnectAttempts), 30_000L); // backoff: 1s, 2s, 4s... max 30s
        reconnectAttempts++;

        Engine.getLogger().info("Reconectando ao Redis em " + delay + "ms...");
        try { Thread.sleep(delay); } catch (InterruptedException ie) { Thread.currentThread().interrupt(); return; }

        load(); // agora tem limite
    }
}
```

---

### Bug #4 — NullPointerException: PAYMENT_CANCELLED sem null-check no player
**Arquivo:** `engine/bukkit/src/main/java/br/lands/dev/engine/bukkit/listener/list/server/RedisListener.java`  
**Linha:** ~linha do bloco `PAYMENT_CANCELLED`

**Problema:** `account.player()` pode retornar `null` se o jogador desconectou antes do cancelamento ser processado. A linha `player.getInventory().remove(...)` explode com NPE.

```java
// ❌ ATUAL
Player player = account.player();

player.getInventory().remove(Material.MAP); // NPE se player == null
```

**Correção:**
```java
// ✅ CORRETO
case PAYMENT_CANCELLED -> {
    PaymentCancelledMessage message = event.getRedisMessage(PaymentCancelledMessage.class);
    if (message == null) return;

    Payment payment = message.getPayment();
    if (payment == null) return;

    Account account = Engine.getAccountController().of(payment.getPayerId());
    if (account == null) return;

    Player player = account.player();

    if (player != null) { // null-check obrigatório
        player.getInventory().remove(Material.MAP);
    }

    account.send("§cO seu pedido para o produto "
        + Util.color(payment.getProduct().getName())
        + "§c foi cancelado!");
    account.sound(Sound.ANVIL_BREAK);
}
```

---

### Bug #5 — ConcurrentModificationException: UpdateListener cooldown
**Arquivo:** `engine/bukkit/src/main/java/br/lands/dev/engine/bukkit/listener/list/server/UpdateListener.java`  
**Linha:** ~57, 86

**Problema:** O código itera `cooldownMap.keySet()` (mesmo sendo `ConcurrentHashMap`, o keySet não garante segurança durante remoção via `cooldownMap.remove()` na mesma iteração) e também pode ter conflito com outras threads que adicionam/removem cooldowns simultaneamente.

```java
// ❌ ATUAL
for (UUID uuid : cooldownManager.getCooldownMap().keySet()) { // iteração
    ...
    cooldownManager.getCooldownMap().remove(player.getUniqueId()); // remoção durante iteração
}
```

**Correção:**
```java
// ✅ CORRETO — usar entrySet com iterator ou coletar keys para remoção posterior
Iterator<Map.Entry<UUID, List<Cooldown>>> mapIterator =
        cooldownManager.getCooldownMap().entrySet().iterator();

while (mapIterator.hasNext()) {
    Map.Entry<UUID, List<Cooldown>> entry = mapIterator.next();
    Player player = Bukkit.getPlayer(entry.getKey());

    if (player == null) {
        mapIterator.remove(); // remove entrada de jogadores offline
        continue;
    }

    List<Cooldown> list = entry.getValue();
    list.removeIf(cooldown -> {
        if (cooldown.expired()) {
            new PlayerCooldownEndEvent(player, cooldown).call();
            return true;
        }
        return false;
    });

    Cooldown display = list.stream().filter(c -> !c.expired() && c.isShowBar()).findFirst().orElse(null);

    if (display != null) {
        cooldownManager.display(player, display);
    } else if (list.isEmpty()) {
        ProtocolHandler.sendBar(player, " ");
        mapIterator.remove();
    }
}
```

---

### Bug #6 — ConcurrentModificationException: HologramListener itera e remove
**Arquivo:** `engine/bukkit/src/main/java/br/lands/dev/engine/bukkit/api/hologram/HologramListener.java`  
**Linha:** `updateHolograms()` — linhas ~57–60 e ~80–82

**Problema:** O método `updateHolograms()` itera `manager.getHolograms().values()` (um `ConcurrentHashMap`) e dentro do loop chama `manager.getHolograms().remove(hologram.getId())` e `manager.removeClient(client)` (que também chama `holograms.remove()`). Mesmo com `ConcurrentHashMap`, remover e reiterar pode pular elementos ou causar comportamento inesperado.

```java
// ❌ ATUAL — remove dentro de iteração do próprio mapa
for (Hologram hologram : manager.getHolograms().values()) {
    ...
    if (hologram.hasExpired()) {
        manager.getHolograms().remove(hologram.getId()); // remove durante iteração
        manager.removeClient(client); // também chama holograms.remove()
    }
}
```

**Correção:**
```java
// ✅ CORRETO — coletar os expirados e remover depois
protected synchronized void updateHolograms() {
    List<Hologram> toRemove = new ArrayList<>();

    for (Hologram hologram : manager.getHolograms().values()) {
        if (hologram == null || hologram.getLocation() == null) continue;

        for (Player player : Bukkit.getOnlinePlayers()) {
            if (!player.getWorld().equals(hologram.getWorld())) {
                hologram.getViewers().remove(player);
                continue;
            }

            if (hologram instanceof HologramClient client) {
                if (client.getReceiver().equals(player) && manager.canSpawn(client, player.getLocation()))
                    client.spawnTo(player);
                else
                    client.despawnTo(player);
            } else if (hologram instanceof HologramServer) {
                if (manager.canSpawn(hologram, player.getLocation()))
                    hologram.spawnTo(player);
                else
                    hologram.despawnTo(player);
            }
        }

        if (hologram.isTemporary()) {
            hologram.updateTemporaryRow();
            if (hologram.hasExpired())
                toRemove.add(hologram);
        }
    }

    // Remove após iterar
    for (Hologram hologram : toRemove) {
        if (hologram instanceof HologramClient client) {
            manager.removeClient(client);
        } else if (hologram instanceof HologramServer) {
            Bukkit.getOnlinePlayers().forEach(hologram::despawnTo);
            manager.getHolograms().remove(hologram.getId());
        }
    }
}
```

---

### Bug #7 — ConcurrentModificationException: HologramManager.removeClients
**Arquivo:** `engine/bukkit/src/main/java/br/lands/dev/engine/bukkit/service/manager/list/HologramManager.java`  
**Linha:** `removeClients(Player player)` — ~144–150

**Problema:** Itera `holograms.values()` e chama `holograms.remove()` dentro do mesmo loop.

```java
// ❌ ATUAL
public void removeClients(Player player) {
    for (Hologram hologram : holograms.values()) {     // iterando
        if (!(hologram instanceof HologramClient client)) continue;
        if (client.getReceiver().equals(player)) {
            client.despawnTo(player);
            holograms.remove(client.getId());          // removendo durante iteração!
        }
    }
}
```

**Correção:**
```java
// ✅ CORRETO
public void removeClients(Player player) {
    holograms.values().stream()
        .filter(h -> h instanceof HologramClient c && c.getReceiver().equals(player))
        .map(h -> (HologramClient) h)
        .collect(java.util.stream.Collectors.toList()) // materializa antes de modificar
        .forEach(client -> {
            client.despawnTo(player);
            holograms.remove(client.getId());
        });
}
```

---

### Bug #8 — ArrayIndexOutOfBoundsException: Sidebar.randomColor
**Arquivo:** `engine/bukkit/src/main/java/br/lands/dev/engine/bukkit/api/sidebar/Sidebar.java`  
**Linha:** ~188–190

**Problema:** `ChatColor.values()` tem 22 valores (índices 0–21). `rowCount` é incrementado a cada `addRow()` ou `blankRow()`. Sidebars com mais de 22 linhas jogam `ArrayIndexOutOfBoundsException`.

```java
// ❌ ATUAL
protected String randomColor(int row) {
    return ChatColor.values()[row].toString() + ChatColor.RESET; // AIOOBE se row >= 22
}
```

**Correção:**
```java
// ✅ CORRETO — usar módulo para ciclar as cores
private static final ChatColor[] DISPLAY_COLORS = {
    ChatColor.BLACK, ChatColor.DARK_BLUE, ChatColor.DARK_GREEN, ChatColor.DARK_AQUA,
    ChatColor.DARK_RED, ChatColor.DARK_PURPLE, ChatColor.GOLD, ChatColor.GRAY,
    ChatColor.DARK_GRAY, ChatColor.BLUE, ChatColor.GREEN, ChatColor.AQUA,
    ChatColor.RED, ChatColor.LIGHT_PURPLE, ChatColor.YELLOW, ChatColor.WHITE
};

protected String randomColor(int row) {
    return DISPLAY_COLORS[row % DISPLAY_COLORS.length].toString() + ChatColor.RESET;
}
```

---

### Bug #9 — UUID Errado para Jogadores Piratas
**Arquivo:** `engine/proxy/src/main/java/br/lands/dev/engine/proxy/listener/list/user/AccountListener.java`  
**Linha:** ~114

**Problema:** O padrão offline do Minecraft é `UUID.nameUUIDFromBytes("OfflinePlayer:" + name.toLowerCase())`. O código usa `name.toUpperCase()`, gerando um UUID diferente do padrão. Jogadores piratas ganham um UUID inconsistente ao reconectar, perdendo todos os dados.

```java
// ❌ ATUAL — UUID ERRADO
connection.setUniqueId(UUID.nameUUIDFromBytes(
    ("OfflinePlayer:" + name.toUpperCase()).getBytes(StandardCharsets.UTF_8)));
```

**Correção:**
```java
// ✅ CORRETO — padrão Minecraft oficial
connection.setUniqueId(UUID.nameUUIDFromBytes(
    ("OfflinePlayer:" + name).getBytes(StandardCharsets.UTF_8)));
```
> **Atenção:** Se já há jogadores no banco com o UUID incorreto, será necessário uma migração de dados antes de aplicar a correção.

---

### Bug #10 — Race Condition: `static int npcCount++`
**Arquivo:** `engine/bukkit/src/main/java/br/lands/dev/engine/bukkit/api/npc/Npc.java`  
**Linha:** ~34, 55

**Problema:** `npcCount` é um campo estático mutável não sincronizado. Se dois NPCs forem criados em threads diferentes simultaneamente (improvável neste contexto mas possível), podem receber o mesmo ID.

```java
// ❌ ATUAL
private static int npcCount = 0;
...
this.npcId = npcCount++; // não é atômico
```

**Correção:**
```java
// ✅ CORRETO
private static final AtomicInteger npcCount = new AtomicInteger(0);
...
this.npcId = npcCount.getAndIncrement(); // operação atômica
```

---

### Bug #11 — Colisão de IDs em Holograms e Hologram ID = 0
**Arquivo:** `engine/bukkit/src/main/java/br/lands/dev/engine/bukkit/service/manager/list/HologramManager.java`  
**Linha:** ~156, 168, 180, 191, 203

**Problema:** `Integer.parseInt(StringUtil.generateNumberCode(5))` pode gerar `"00000"` → ID `0`. Além disso, como é aleatório, pode gerar o mesmo ID para dois holograms diferentes, sobrescrevendo o hologram existente no mapa.

```java
// ❌ ATUAL — colisão de IDs aleatória
int id = Integer.parseInt(StringUtil.generateNumberCode(5));
```

**Correção:**
```java
// ✅ CORRETO — ID sequencial e atômico
private final AtomicInteger hologramIdCounter = new AtomicInteger(1);

private int nextHologramId() {
    return hologramIdCounter.getAndIncrement();
}

// Substituir Integer.parseInt(StringUtil.generateNumberCode(5)) por:
int id = nextHologramId();
```

---

## 🟠 ALTOS

---

### Bug #12 — UpdateType MINUTE/HOUR nunca acionado (lógica ternária errada)
**Arquivo:** `engine/bukkit/src/main/java/br/lands/dev/engine/bukkit/service/task/list/update/AsyncUpdateTask.java` e `SyncUpdateTask.java`  
**Linha:** ~25–27

**Problema:** A expressão ternária aninhada avalia `ticks % 20 == 0` primeiro. Se for verdadeiro, retorna `SECOND` e para. Os casos `MINUTE` e `HOUR` **nunca serão alcançados** porque quando `ticks % 1200 == 0`, `ticks % 20 == 0` também é verdadeiro.

```java
// ❌ ATUAL — MINUTE e HOUR nunca acionados
UpdateType type = ticks % 20 == 0 ? UpdateType.SECOND
        : ticks % 1200 == 0 ? UpdateType.MINUTE
        : ticks % 72000 == 0 ? UpdateType.HOUR : UpdateType.TICK;
```

**Correção — checar do mais específico para o mais geral:**
```java
// ✅ CORRETO
UpdateType type;
if (ticks % 72000 == 0) {
    type = UpdateType.HOUR;
} else if (ticks % 1200 == 0) {
    type = UpdateType.MINUTE;
} else if (ticks % 20 == 0) {
    type = UpdateType.SECOND;
} else {
    type = UpdateType.TICK;
}
```

---

### Bug #13 — hasCooldown: remoção do cooldown errado + ConcurrentModification
**Arquivo:** `engine/bukkit/src/main/java/br/lands/dev/engine/bukkit/service/manager/list/CooldownManager.java`  
**Linha:** ~108–120

**Problema duplo:**  
1. Itera `cooldownList` com `for-each` e chama `removeCooldown()` que usa seu próprio `Iterator` — causa `ConcurrentModificationException`.  
2. Quando encontra um cooldown expirado, remove usando o `cooldownName` passado como parâmetro, não o nome do cooldown expirado. Pode remover o cooldown errado.

```java
// ❌ ATUAL — dois bugs em uma função
for (Cooldown cooldown : cooldownList) {    // iteração com for-each
    if (cooldown.expired())
        removeCooldown(player, cooldownName); // remove pelo nome passado, não pelo expirado!
    if (cooldown.getName().equalsIgnoreCase(cooldownName))
        return true;
}
```

**Correção:**
```java
// ✅ CORRETO
public boolean hasCooldown(Player player, String cooldownName) {
    List<Cooldown> cooldownList = cooldownMap.get(player.getUniqueId());
    if (cooldownList == null) return false;

    Iterator<Cooldown> it = cooldownList.iterator();
    boolean found = false;

    while (it.hasNext()) {
        Cooldown cooldown = it.next();
        if (cooldown.expired()) {
            it.remove(); // remove o ATUAL expirado, com iterator seguro
            new PlayerCooldownEndEvent(player, cooldown).call();
            continue;
        }
        if (cooldown.getName().equalsIgnoreCase(cooldownName))
            found = true;
    }

    return found;
}
```

---

### Bug #14 — Login bloqueante na Main Thread do BungeeCord
**Arquivo:** `engine/proxy/src/main/java/br/lands/dev/engine/proxy/listener/list/user/AccountListener.java`  
**Linha:** ~120–170 (`onLogin`)

**Problema:** O `LoginEvent` do BungeeCord funciona com `registerIntent`/`completeIntent` para ser async. Porém a leitura MongoDB (`data.of(id, true)`) é síncrona e bloqueia o thread do evento enquanto espera o banco responder. Em picos de conexão, isso trava todos os logins simultâneos.

```java
// ❌ ATUAL — MongoDB bloqueante no thread de login
@EventHandler
public void onLogin(LoginEvent event) {
    event.registerIntent(engine);
    // ... código síncrono bloqueante
    Account account = Optional.ofNullable(data.of(id, true)) // bloqueia aqui
            .orElseGet(() -> data.save(new Account(id, name, ...)));
    event.completeIntent(engine);
}
```

**Correção:**
```java
// ✅ CORRETO — executar em thread separada
@EventHandler
public void onLogin(LoginEvent event) {
    PendingConnection connection = event.getConnection();
    UUID id = connection.getUniqueId();
    String name = connection.getName();

    event.registerIntent(engine);

    engine.getProxy().getScheduler().runAsync(engine, () -> {
        try {
            // Toda a lógica bloqueante aqui
            Account account = Optional.ofNullable(data.of(id, true))
                    .orElseGet(() -> data.save(new Account(id, name, connection.isOnlineMode())));

            if (account == null) {
                data.removeCache(id);
                event.setCancelled(true);
                event.setCancelReason(TextComponent.fromLegacyText(Constant.PROFILE_LOAD_FAILED_MESSAGE));
                return;
            }

            // ... resto da lógica
            account.proxyEvaluation(connection);
            controller.save(account);

        } catch (Exception e) {
            Engine.getLogger().log(Level.SEVERE, "Erro ao carregar conta de " + name, e);
            event.setCancelled(true);
            event.setCancelReason(TextComponent.fromLegacyText(Constant.PROFILE_LOAD_FAILED_MESSAGE));
        } finally {
            event.completeIntent(engine);
        }
    });
}
```

---

### Bug #15 — Redis `KEYS` com O(N): bloqueia o Redis inteiro
**Arquivo:** `engine/src/main/java/br/lands/dev/engine/backend/database/type/redis/RedisDatabase.java`  
**Linha:** ~249, ~272

**Problema:** O comando `KEYS pattern*` é O(N) e bloqueia o Redis single-thread durante toda a varredura. Com milhares de chaves, isso trava todas as outras operações Redis do servidor inteiro.

```java
// ❌ ATUAL — KEYS bloqueia o Redis
Set<String> keys = jedis.keys(key + "*");
```

**Correção — usar SCAN:**
```java
// ✅ CORRETO — SCAN é iterativo e não bloqueia
public <T> List<T> loadAll(String key, Class<T> type) {
    List<T> list = new ArrayList<>();

    try (Jedis jedis = getResource()) {
        String cursor = "0";
        ScanParams params = new ScanParams().match(key + "*").count(100);

        do {
            ScanResult<String> result = jedis.scan(cursor, params);
            cursor = result.getCursor();

            for (String keyName : result.getResult()) {
                Map<String, String> fields = jedis.hgetAll(keyName);
                if (fields == null || fields.isEmpty()) continue;
                fields.values().removeIf(Objects::isNull);
                T object = JsonUtil.mapToObject(fields, type);
                if (object != null) list.add(type.cast(object));
            }
        } while (!cursor.equals("0"));
    }

    return list;
}

public void removeAll(String key) {
    try (Jedis jedis = getResource()) {
        String cursor = "0";
        ScanParams params = new ScanParams().match(key + "*").count(100);

        do {
            ScanResult<String> result = jedis.scan(cursor, params);
            cursor = result.getCursor();

            if (!result.getResult().isEmpty()) {
                jedis.del(result.getResult().toArray(new String[0]));
            }
        } while (!cursor.equals("0"));
    }
}
```

---

### Bug #16 — Memory Leak: ExecutorService nunca fechado
**Arquivo:** `engine/proxy/src/main/java/br/lands/dev/engine/proxy/listener/list/user/AccountListener.java`  
**Linha:** ~44

**Problema:** `executor` é declarado como `static final` mas nunca é utilizado e nunca é encerrado. Thread pool aberto indefinidamente.

```java
// ❌ ATUAL — nunca usado, nunca fechado
private static final ExecutorService executor = Executors.newCachedThreadPool();
```

**Correção:** Se não é utilizado, **remova**. Se for usado no futuro:
```java
// ✅ CORRETO — registrar shutdown no onDisable do plugin
private static final ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor(); // Java 21

// No ProxyEngine.onDisable():
AccountListener.shutdownExecutor();

// No AccountListener:
public static void shutdownExecutor() {
    executor.shutdown();
    try {
        if (!executor.awaitTermination(5, TimeUnit.SECONDS))
            executor.shutdownNow();
    } catch (InterruptedException e) {
        executor.shutdownNow();
        Thread.currentThread().interrupt();
    }
}
```

---

### Bug #17 — Loop de Inventário: `allowClose = false` causa loop infinito
**Arquivo:** `engine/bukkit/src/main/java/br/lands/dev/engine/bukkit/listener/list/server/MenuListener.java`  
**Linha:** ~62–67

**Problema:** Quando `allowClose = false`, `onInventoryClose` chama `menu.show()` que chama `player.openInventory()`. Em algumas versões do Paper/CraftBukkit, abrir um inventário dentro do evento `InventoryCloseEvent` pode disparar outro `InventoryCloseEvent`, criando um loop.

```java
// ❌ ATUAL — possível loop
@EventHandler
public void onInventoryClose(InventoryCloseEvent event) {
    Menu menu = manager.of(event.getPlayer().getUniqueId());
    if (menu != null && !menu.isAllowClose()) {
        menu.show(); // abre inventário DENTRO do evento de fechar
        return;
    }
    removeMenu(event.getPlayer().getUniqueId());
}
```

**Correção — usar scheduler com delay de 1 tick:**
```java
// ✅ CORRETO
@EventHandler
public void onInventoryClose(InventoryCloseEvent event) {
    if (!(event.getPlayer() instanceof Player player)) return;

    Menu menu = manager.of(player.getUniqueId());

    if (menu != null && !menu.isAllowClose()) {
        // Reabrir no próximo tick, nunca dentro do evento de fechar
        Bukkit.getScheduler().runTaskLater(BukkitEngine.getInstance(), menu::show, 1L);
        return;
    }

    removeMenu(player.getUniqueId());
}
```

---

### Bug #18 — UserModel.map: synchronizedMap insuficiente para iterações
**Arquivo:** `engine/bukkit/src/main/java/br/lands/dev/engine/bukkit/service/user/UserModel.java`  
**Linha:** ~27

**Problema:** `Collections.synchronizedMap(new HashMap<>())` garante que operações individuais (`put`, `get`, `remove`) são thread-safe, mas iterações sobre `values()` ou `stream()` ainda requerem sincronização manual externa. Os métodos `getList()` e `list()` fazem stream sem sincronização.

```java
// ❌ ATUAL — insuficiente para iterações
private static final Map<UUID, UserModel> map = Collections.synchronizedMap(new HashMap<>());

// getList() e list() iteram sem lock externo
public static List<UserModel> getList() {
    return map.values().stream()... // não seguro
}
```

**Correção:**
```java
// ✅ CORRETO — ConcurrentHashMap é suficiente para leitura/escrita e iteração simultânea
private static final ConcurrentHashMap<UUID, UserModel> map = new ConcurrentHashMap<>();

// ConcurrentHashMap.values().stream() é seguro para leitura concorrente
public static List<UserModel> getList() {
    return new ArrayList<>(map.values()); // snapshot seguro
}
```

---

### Bug #19 — Auth: User criado mas nunca armazenado
**Arquivo:** `authentication/src/main/java/br/lands/dev/auth/listener/UserListener.java`  
**Linha:** ~55–57

**Problema:** `User` herda de `UserModel` que chama `map.put(id, this)` no construtor. Porém o `User` criado apenas chama `user.handle()` e é descartado. O `User` fica no `UserModel.map`, mas nenhum código no plugin de autenticação mantém a referência tipada para acessar `user.getMember()`, `user.isLocked()`, etc., diretamente.

```java
// ⚠️ ATUAL — User armazenado indiretamente via UserModel, mas sem controle explícito
User user = new User(member);
user.handle();
// user sai de escopo mas continua em UserModel.map via construtor
```

**Melhoria — armazenar explicitamente em um Controller local:**
```java
// ✅ MELHOR — controlador próprio para facilitar acesso
public class UserManager extends Controller<UUID, User> {
    private static UserManager instance;
    public static UserManager getInstance() { return instance; }

    @Override
    public void save(User user) {
        getCache().put(user.getMember().getId(), user);
    }
}

// Em UserListener.onPlayerJoin:
User user = new User(member);
UserManager.getInstance().save(user);
user.handle();

// Em UserListener.onPlayerQuit / onPlayerKick:
UserManager.getInstance().remove(player.getUniqueId());
```

---

### Bug #20 — Skin bloqueando Main Thread no join
**Arquivo:** `engine/bukkit/src/main/java/br/lands/dev/engine/bukkit/listener/list/user/AccountListener.java`  
**Linha:** `joinCheckup()` — linha da chamada a `MinecraftAccountService.getSkinTexture()`

**Problema:** `PlayerJoinEvent` é síncrono (Main Thread). A chamada `MinecraftAccountService.getSkinTexture()` é uma requisição HTTP para a Mojang API, podendo levar centenas de milissegundos. Isso congela o servidor inteiro durante o join.

```java
// ❌ ATUAL — HTTP na main thread
if (!account.hasSkin()) {
    SkinTexture skinTexture = MinecraftAccountService.getSkinTexture(player.getUniqueId()); // HTTP!
    Skin skin = new Skin(SkinCategory.OWN, player.getUniqueId(), player.getName(), skinTexture);
    account.setSkin(skin);
}
```

**Correção:**
```java
// ✅ CORRETO — buscar skin de forma assíncrona
if (!account.hasSkin()) {
    Engine.getExecutor().async(() -> {
        SkinTexture skinTexture = MinecraftAccountService.getSkinTexture(player.getUniqueId());
        Skin skin = new Skin(SkinCategory.OWN, player.getUniqueId(), player.getName(), skinTexture);
        account.setSkin(skin);

        // Aplicar skin de volta na main thread
        Engine.getExecutor().sync(() -> {
            if (player.isOnline()) {
                ProtocolHandler.changePlayerSkin(player, skin);
            }
        });
    });
}
```

---

## 🟡 MÉDIOS

---

### Bug #21 — GC Pressure: `new ArrayList<>()` dentro de cada iteração Redis
**Arquivo:** `engine/src/main/java/br/lands/dev/engine/backend/database/type/redis/RedisDatabase.java`  
**Linha:** `loadAll()` — ~246

**Problema:** Para cada chave encontrada, `JsonUtil.mapToObject()` provavelmente cria objetos intermediários. Em cenários de carga alta (ex: carregar todos os clãs), isso cria muito lixo para o GC.

**Correção:** Pré-alocar a lista com capacidade estimada e processar em pipeline Redis.

---

### Bug #22 — Sidebar não thread-safe
**Arquivo:** `engine/bukkit/src/main/java/br/lands/dev/engine/bukkit/api/sidebar/Sidebar.java`

**Problema:** `List<SidebarRow> rows` é um `ArrayList`. `display()` é chamado na main thread, mas `updateRow()` pode ser chamado de eventos async (ex: `AsyncUpdateEvent`). Dois acessos simultâneos ao mesmo `ArrayList` causam `ConcurrentModificationException`.

**Correção:**
```java
// Substituir
private final List<SidebarRow> rows = new ArrayList<>();
// Por
private final List<SidebarRow> rows = new CopyOnWriteArrayList<>();
```

---

### Bug #23 e #24 — `Hologram.viewers` e `Npc.viewers` não thread-safe
**Arquivos:** `Hologram.java` e `Npc.java`

**Problema:** `Set<Player> viewers = new HashSet<>()` não é thread-safe. `spawnTo()` e `despawnTo()` adicionam/removem do set. Com múltiplos jogadores conectando/desconectando em paralelo, pode ocorrer `ConcurrentModificationException`.

**Correção:**
```java
// Substituir HashSet por CopyOnWriteArraySet
private final Set<Player> viewers = new CopyOnWriteArraySet<>();
```

---

### Bug #25 — Mensagem errada no teleporte
**Arquivo:** `engine/bukkit/src/main/java/br/lands/dev/engine/bukkit/listener/list/server/RedisListener.java`  
**Bloco:** `ACCOUNT_TELEPORT_REQUEST`

**Problema:** A mensagem de sucesso usa `sender.getName()` em vez de `receiver.getName()`.

```java
// ❌ ATUAL
sender.sendMessage("§aEnviado para '" + sender.getName() + "'"); // deveria ser receiver
```

**Correção:**
```java
// ✅ CORRETO
sender.sendMessage("§aEnviado para '" + receiver.getName() + "'");
```

---

### Bug #26 — VanishHandler guarda referência a `Player` (memory leak)
**Arquivo:** `engine/bukkit/src/main/java/br/lands/dev/engine/bukkit/api/vanish/VanishHandler.java`

**Problema:** `CopyOnWriteArraySet<Player>` guarda objetos `Player`. Se um jogador em vanish desconectar sem passar pelo `VanishHandler.remove()`, a referência ao `Player` permanece no set, impedindo o GC de coletar o objeto.

**Correção:**
```java
// Guardar UUIDs em vez de Player
private static final Set<UUID> vanishList = new CopyOnWriteArraySet<>();

// E resolver via Bukkit.getPlayer(uuid) quando necessário
public static boolean has(Player player) {
    return vanishList.contains(player.getUniqueId());
}
```

---

### Bug #27 — RedisDatabase.save() não atômico: TOCTOU
**Arquivo:** `engine/src/main/java/br/lands/dev/engine/backend/database/type/redis/RedisDatabase.java`  
**Linha:** `save()` e `saveDefault()`

**Problema:** A verificação `if (jedis.exists(key)) return;` e o `jedis.hmset(key, fields)` não são atômicos. Dois servidores podem verificar simultaneamente, ambos encontrar `exists = false`, e ambos sobrescrever o mesmo dado.

**Correção — usar SET NX (Set if Not eXists):**
```java
// ✅ CORRETO para saveDefault
public void saveDefault(String key, Object value) {
    try (Jedis jedis = getResource()) {
        jedis.setnx(key, value.toString()); // atômico
    }
}

// Para save com hash, usar HSETNX ou transação Lua
public void save(String key, Object object) {
    try (Jedis jedis = getResource()) {
        // Usar Lua script para atomicidade
        String script = "if redis.call('exists', KEYS[1]) == 0 then " +
                        "return redis.call('hmset', KEYS[1], unpack(ARGV)) " +
                        "else return 0 end";
        // ... implementar com fields como ARGV
    }
}
```

---

### Bug #28 — `AsyncPlayerPreLoginEvent` bloqueante (Bukkit)
**Arquivo:** `engine/bukkit/src/main/java/br/lands/dev/engine/bukkit/listener/list/user/AccountListener.java`

**Problema:** Embora o evento seja `Async`, a chamada `data.of(id, true)` é bloqueante. Múltiplos logins simultâneos competem pelo pool de conexões MongoDB. No Paper/PandaSpigot 1.8, essa thread async ainda conta como overhead do servidor.

**Melhoria:** Usar `CompletableFuture` para não bloquear a thread do evento:
```java
// A lógica já está em AsyncPlayerPreLoginEvent, mas garantir que data.of()
// não faz operações desnecessariamente caras (sem índice no MongoDB, por exemplo)
// Verifique se existe índice no campo "id" (UUID) na collection de contas.
```

---

### Bug #29 — `System.out.println` em produção
**Arquivos:** `RedisListener.java` (Bukkit) ~linha do PAYMENT_RECEIVED, `ServerListener.java`

**Problema:** `System.out.println` não passa pelo sistema de logging do Paper e polui os logs sem timestamp ou nível. Também é mais lento que o logger.

**Correção:**
```java
// Substituir
System.out.println("Pagamento recebido:");
// Por
Engine.getLogger().info("[Payment] Pagamento recebido processado.");

// Substituir
System.out.println("[Chat] " + event.getSender().getName() + ": " + event.getMessage());
// Por
Engine.getLogger().info("[Chat] " + event.getSender().getName() + ": " + event.getMessage());
```

---

### Bug #30 — Menu.contents usa HashMap
**Arquivo:** `engine/bukkit/src/main/java/br/lands/dev/engine/bukkit/api/menu/Menu.java`

**Problema:** `contents = new HashMap<>()` é acessado em `MenuListener.onInventoryUpdate` (evento async) e na main thread. Dois acessos simultâneos ao `HashMap` podem corromper os dados.

**Correção:**
```java
// Substituir
this.contents = new HashMap<>();
// Por
this.contents = new ConcurrentHashMap<>();
```

---

## 🟢 BAIXOS

---

### Bug #31 — Variável `last` nunca usada em Menu.page()
**Arquivo:** `engine/bukkit/src/main/java/br/lands/dev/engine/bukkit/api/menu/Menu.java`  
**Linha:** `page()` — ~linha com `int last = initialSlot;`

```java
// ❌ ATUAL — `last` declarado mas nunca lido após ser reatribuído
int last = initialSlot;
// ... loop
last = initialSlot; // reatribuído mas nunca mais lido
```
Remover ou revisar a lógica de paginação.

---

### Bug #32 — TaskManager.tasks é ArrayList não thread-safe
**Arquivo:** `engine/bukkit/src/main/java/br/lands/dev/engine/bukkit/service/manager/list/TaskManager.java`

```java
// Substituir
private static final List<Task> tasks = new ArrayList<>();
// Por
private static final List<Task> tasks = new CopyOnWriteArrayList<>();
```

---

### Bug #33 — ExecutorService declarado mas nunca usado (código morto)
**Arquivo:** `engine/proxy/src/main/java/br/lands/dev/engine/proxy/listener/list/user/AccountListener.java`  
**Linha:** ~44

```java
// Remover completamente
private static final ExecutorService executor = Executors.newCachedThreadPool();
```

---

### Bug #34 — VanishHandler: GameMode via scheduler pode ser cancelado
**Arquivo:** `engine/bukkit/src/main/java/br/lands/dev/engine/bukkit/api/vanish/VanishHandler.java`

**Problema:** `setGameMode(CREATIVE)` é agendado com delay de 10 ticks. Se o player desconectar antes, o scheduler ainda dispara e tenta acessar um Player offline.

```java
// ✅ CORRETO
Bukkit.getScheduler().runTaskLater(BukkitEngine.getInstance(), () -> {
    if (player.isOnline())
        player.setGameMode(GameMode.CREATIVE);
}, 10L);
```

---

## 📋 Resumo de Segurança

| Item | Status |
|---|---|
| Credenciais Redis em código | 🔴 EXPOSTO |
| Token Discord em código | 🔴 EXPOSTO |
| UUID pirata inconsistente | 🔴 DADOS CORROMPIDOS |
| Login MongoDB bloqueante | 🟠 DEGRADAÇÃO DE PERFORMANCE |
| Redis KEYS O(N) | 🟠 RISCO DE TRAVAMENTO |
| HTTP Mojang na Main Thread | 🟠 TICK LAG |

---

## 🏗️ Recomendações de Arquitetura

1. **Variáveis de ambiente** para todas as credenciais. Use um arquivo `.env` que nunca entra no repositório.
2. **Migrar para Virtual Threads (Java 21)** nas operações I/O do Redis e MongoDB:
   ```java
   // Executor com Virtual Threads (Java 21)
   ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();
   ```
3. **Adicionar índice no MongoDB** no campo `id` (UUID) de todas as collections de contas para garantir `O(log N)` nas buscas.
4. **Separar `RedisDatabase.loadAll()`** de operações de login — use `SCAN` com cursor paginado.
5. **Implementar circuit breaker** na reconexão Redis para evitar loops.
6. **Centralizar configuração** em um `Config.java` com leitura de `config.json` ou variáveis de ambiente.

---

*Auditoria gerada em 2026-06-29. Total de arquivos analisados: ~300+ Java, todos os módulos (engine, engine:bukkit, engine:proxy, authentication, hub, event, minigame:bedwars, minigame:practice, minigame:pvp, minigame:aquatic, binding, discord-client, website).*
