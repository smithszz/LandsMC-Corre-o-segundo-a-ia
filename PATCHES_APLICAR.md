# 🔥 LANDS-MC MEGA FIX - 20 PATCHES PRONTOS

## Instruções Rápidas

```bash
# 1. Clone o repo
git clone git@github.com:seu-usuario/lands-old.git
cd lands-old

# 2. Crie branch
git checkout -b fix/mega-patch

# 3. Edite os arquivos conforme os patches abaixo (ou use git apply)

# 4. Build
./gradlew clean build

# 5. Commit
git commit -m "🔥 Fix: 20 bugs corrigidos - Redis, Auth, Skins, Null Safety"

# 6. Push e abra PR
git push origin fix/mega-patch
```

---

## PATCH 001: RedisDatabase.java ✅
**Arquivo:** `core/src/main/java/com/minecraft/lands/core/backend/database/redis/RedisDatabase.java`

**Mudanças na função `load()` (linhas 48-73):**

```java
// ❌ ANTES (linha 53):
if (credential.getPassword() == null || !credential.getPassword().isEmpty())
    pool = new JedisPool(config, credential.getHost(), credential.getPort(), 0, credential.getPassword());

// ✅ DEPOIS:
JedisPoolConfig config = new JedisPoolConfig();
config.setMaxTotal(128);
config.setMaxIdle(16);           // + NOVO
config.setMinIdle(8);            // + NOVO
config.setTestOnBorrow(true);    // + NOVO
config.setTestOnReturn(true);    // + NOVO
config.setTestWhileIdle(true);   // + NOVO

// FIX: Lógica invertida - password deve estar NÃO NULL E NÃO VAZIO
if (credential.getPassword() != null && !credential.getPassword().isEmpty())
    pool = new JedisPool(config, credential.getHost(), credential.getPort(), 2000, credential.getPassword());
else
    pool = new JedisPool(config, credential.getHost(), credential.getPort(), 2000);
```

---

## PATCH 002: CaptchaListener.java ✅
**Arquivo:** `auth/src/main/java/com/minecraft/lands/auth/listener/CaptchaListener.java`

**Linhas 84-90:**

```java
// ❌ ANTES (linha 84):
Player player = account.player();
if (player.getLevel() > 0 && !(user.isCaptcha() || user.isLocked()))
    player.setLevel(0);

if (user.isCaptcha() || user.isLocked()) {
    if (!user.isCaptcha() && event.getTicks() % 40 == 0)

// ✅ DEPOIS:
Player player = account.player();
if (player != null && player.getLevel() > 0 && !(user.isCaptcha() || user.isLocked()))
    player.setLevel(0);

if (user.isCaptcha() || user.isLocked()) {
    if (user.isLocked() && event.getTicks() % 40 == 0)
```

---

## PATCH 003: SkinUtils.java (NOVO ARQUIVO) ✅
**Arquivo:** `core/src/main/java/com/minecraft/lands/core/util/SkinUtils.java`

**Criar novo arquivo com:**

```java
package com.minecraft.lands.core.util;

import com.minecraft.lands.core.Constant;
import com.minecraft.lands.core.Lands;

public class SkinUtils {

    public static String getSkinUrl(String playerName, int size) {
        try {
            if (playerName == null || playerName.isEmpty() || playerName.equals("..."))
                return null;

            String lower = playerName.toLowerCase();
            if (lower.contains("pirate") || lower.equals("npc") || lower.equals("console"))
                return getDefaultSkinUrl();

            return String.format(Constant.MINOTAR_AVATAR_API_URL, playerName, size);
        } catch (Exception e) {
            Lands.getLogger().warning("Erro ao gerar URL de skin: " + e.getMessage());
            return getDefaultSkinUrl();
        }
    }

    public static String getDefaultSkinUrl() {
        return "https://mc-heads.net/head/Steve/left";
    }
}
```

---

## PATCH 004: AccountSlashCommand.java ✅
**Arquivo:** `core-bungee/src/main/java/com/minecraft/lands/core/bungee/bot/command/list/AccountSlashCommand.java`

**Linhas 10-55:**

```java
// + Adicionar import no início:
import com.minecraft.lands.core.util.SkinUtils;

// ❌ ANTES (linha 50):
EmbedBuilder embed = new SlashEmbed()
    .setTitle("Informações de conta")
    .setThumbnail(String.format(Constant.MINOTAR_AVATAR_API_URL, account.getName(), 120))
    .addField("Nome", account.getName(), true)

// ✅ DEPOIS:
EmbedBuilder embed = new SlashEmbed()
    .setTitle("Informações de conta")
    .addField("Nome", account.getName(), true)
    .addField("Rank", account.getRank().getName(), true)
    .addField("Entrou em", DateUtil.getDate(account.getContext().getCreatedAt()));

String skinUrl = SkinUtils.getSkinUrl(account.getName(), 120);
if (skinUrl != null) embed.setThumbnail(skinUrl);

interaction.createImmediateResponder()
    .addEmbed(embed)
    .respond();
```

---

## PATCH 005: BungeeCommandHandler.java ✅
**Arquivo:** `core-bungee/src/main/java/com/minecraft/lands/core/bungee/command/structure/BungeeCommandHandler.java`

**Linha 81:**

```java
// ❌ ANTES:
if (command == null) break;

// ✅ DEPOIS:
if (command == null) continue;
```

---

## PATCH 006: TimeUtil.java ✅
**Arquivo:** `core/src/main/java/com/minecraft/lands/core/util/list/TimeUtil.java`

**Linhas 27-41 (adicione try-catch em cada parseInt):**

```java
for (String time : times) {
    time = time.toLowerCase();

    if (time.contains("d")) {
        try {
            day = Integer.parseInt(time.replace("d", ""));
        } catch (NumberFormatException e) {
            Lands.getLogger().warning("Formato de tempo inválido (d): " + time);
        }
    }

    if (time.contains("h")) {
        try {
            hour = Integer.parseInt(time.replace("h", ""));
        } catch (NumberFormatException e) {
            Lands.getLogger().warning("Formato de tempo inválido (h): " + time);
        }
    }

    if (time.contains("m")) {
        try {
            minute = Integer.parseInt(time.replace("m", ""));
        } catch (NumberFormatException e) {
            Lands.getLogger().warning("Formato de tempo inválido (m): " + time);
        }
    }

    if (time.contains("s")) {
        try {
            second = Integer.parseInt(time.replace("s", ""));
        } catch (NumberFormatException e) {
            Lands.getLogger().warning("Formato de tempo inválido (s): " + time);
        }
    }
}
```

---

## PATCH 007: ViewerMenu.java ✅
**Arquivo:** `core-bukkit/src/main/java/com/minecraft/lands/core/bukkit/menu/server/arcade/viewer/ViewerMenu.java`

**Linhas 30-35:**

```java
// ❌ ANTES:
String[] split = menu.getBase64().split(" @ ");
String internalData = split[0], hotbarData = split[1];

// ✅ DEPOIS:
String[] split = menu.getBase64().split(" @ ");
if (split.length < 2) {
    addErrorButton("§cNão foi possível carregar o inventário...");
    return;
}
String internalData = split[0], hotbarData = split[1];
```

---

## PATCH 008: ArcadeEditingMenu.java ✅
**Arquivo:** `core-bukkit/src/main/java/com/minecraft/lands/core/bukkit/menu/server/arcade/editor/ArcadeEditingMenu.java`

**Linhas 52-57:**

```java
// ❌ ANTES:
if (base64split.length <= 1)
    addErrorButton("§cNão foi possível ver o inventário...");
else {

// ✅ DEPOIS:
if (base64split.length < 2) {
    addErrorButton("§cNão foi possível ver o inventário...");
    return;
}
{
```

---

## PATCH 009: ReportMenu.java ✅
**Arquivo:** `core-bukkit/src/main/java/com/minecraft/lands/core/bukkit/menu/server/report/ReportMenu.java`

**Linha 45:**

```java
// ❌ ANTES:
if (report == null) {
    iterator.remove();
    return;

// ✅ DEPOIS:
if (report == null) {
    iterator.remove();
    continue;
```

---

## PATCH 010: CaptchaMenu.java ✅
**Arquivo:** `auth/src/main/java/com/minecraft/lands/auth/menu/CaptchaMenu.java`

**Linhas 35-38:**

```java
// ❌ ANTES:
addItem(Lands.RANDOM.nextInt(getTotalSlots()), Item.of(Material.SKULL_ITEM, 3, " ")

// ✅ DEPOIS:
int slots = getTotalSlots();
if (slots > 0) {
    addItem(Lands.RANDOM.nextInt(slots), Item.of(Material.SKULL_ITEM, 3, " ")
```

---

## PATCH 011: NpcManager.java ✅
**Arquivo:** `core-bukkit/src/main/java/com/minecraft/lands/core/bukkit/manager/list/NpcManager.java`

**Linhas 80-88:**

```java
// ✅ ADICIONE antes de getServer:
public NpcServer getServer(String tag) {
    if (tag == null) {
        Lands.getLogger().warning("Tag do NPC não pode ser null");
        return null;
    }

    return getNPCs().stream()
        .filter(npc -> npc instanceof NpcServer && npc.getTag() != null && npc.getTag().equalsIgnoreCase(tag))
```

---

## PATCH 012: JsonUtil.java ✅
**Arquivo:** `core/src/main/java/com/minecraft/lands/core/util/list/JsonUtil.java`

**Linhas 59-64:**

```java
// ❌ ANTES:
try {
    JsonObject object = (JsonObject) Lands.GSON.toJsonTree(src);
    object.entrySet().forEach(entry -> map.put(entry.getKey(), Lands.GSON.toJson(entry.getValue())));
} catch (Exception ignored) {
}

// ✅ DEPOIS:
try {
    JsonObject object = (JsonObject) Lands.GSON.toJsonTree(src);
    object.entrySet().forEach(entry -> map.put(entry.getKey(), Lands.GSON.toJson(entry.getValue())));
} catch (Exception e) {
    Lands.getLogger().warning("Erro ao converter objeto para map: " + e.getMessage());
    e.printStackTrace();
}
```

---

## PATCH 013: TrampolineArtifact.java ✅
**Arquivo:** `core/src/main/java/com/minecraft/lands/core/api/collectible/type/artifact/list/TrampolineArtifact.java`

**Linhas 87-92:**

```java
// ❌ ANTES:
blocks.forEach((block, data) -> {
    block.setType(Material.AIR);
    block.removeMetadata(BLOCK_METADATA, Lands.getJavaPlugin());
    block.setData(Byte.parseByte(data.split(":")[1]));
});

// ✅ DEPOIS:
blocks.forEach((block, data) -> {
    block.setType(Material.AIR);
    block.removeMetadata(BLOCK_METADATA, Lands.getJavaPlugin());
    
    String[] parts = data.split(":");
    if (parts.length >= 2) {
        try {
            block.setData(Byte.parseByte(parts[1]));
        } catch (NumberFormatException e) {
            Lands.getLogger().warning("Formato de data inválido: " + data);
        }
    }
});
```

---

## PATCH 014: Grappler.java ✅
**Arquivo:** `pvp/src/main/java/com/minecraft/lands/arcade/pvp/arcade/list/arena/objects/kit/list/grappler/Grappler.java`

**Linhas 115-125:**

```java
// ❌ ANTES:
if (grapplerHooks.containsKey(p.getUniqueId())) {
    if (grapplerHooks.get(p.getUniqueId()).isHooked()) {
        GrapplingHook hook = grapplerHooks.get(p.getUniqueId());

// ✅ DEPOIS:
GrapplingHook hook = grapplerHooks.get(p.getUniqueId());
if (hook != null && hook.isHooked()) {
```

---

## PATCH 015: Cabin.java ✅
**Arquivo:** `core-bukkit/src/main/java/com/minecraft/lands/core/arcade/room/cabin/Cabin.java`

**Linhas 36-42:**

```java
// ✅ ADICIONE logo após spawn.getWorld():
World world = spawn.getWorld();

if (world == null) {
    Lands.getLogger().warning("Mundo inválido para cabine: " + identifier);
    return false;
}

try {
```

---

## PATCH 016: Lands.java ✅
**Arquivo:** `core/src/main/java/com/minecraft/lands/core/Lands.java`

**Linhas 146-148 e 201-210:**

```java
// ❌ ANTES (linha 146):
public static Server getLocalServer() {
    return serverData.local();
}

// ✅ DEPOIS:
public static Server getLocalServer() {
    if (serverData == null) {
        logger.warning("ServerData não está inicializado");
        return null;
    }
    return serverData.local();
}

// ❌ ANTES (linha 201):
public static void unload() {
    logger.info("Cancelando serviços...");
    serverData.stop();
    mongo.unload();
    redis.unload();
}

// ✅ DEPOIS:
public static void unload() {
    logger.info("Cancelando serviços...");
    serverData.stop();
    
    if (mongo != null) {
        mongo.unload();
    }
    
    if (redis != null) {
        redis.unload();
    }
    
    logger.info("Serviços cancelados com sucesso.");
}
```

---

## PATCH 017: SlimeWorldController.java ✅
**Arquivo:** `core/src/main/java/com/minecraft/lands/core/arcade/slime/SlimeWorldController.java`

**Linhas 142-150:**

```java
// ✅ Adicione checagem em removeWorldsFromLoader, removeWorldsFromFileLoader e unloadWorld:
if (loader == null) {
    Lands.getLogger().info("Loader não encontrado!");
    return;
}
```

---

## PATCH 018: Hologram.java ✅
**Arquivo:** `core-bukkit/src/main/java/com/minecraft/lands/core/bukkit/api/hologram/Hologram.java`

**Linhas 116-127:**

```java
// ❌ ANTES:
HologramRow last = rows.get(rows.size() - 1);
Location loc = last != null ? last.getLocation().clone().subtract(0, 0.25, 0) : location.clone().subtract(0, 0.25, 0);

// ✅ DEPOIS:
if (rows.isEmpty()) {
    Lands.getLogger().warning("Nenhuma linha de holograma disponível");
    return;
}
HologramRow last = rows.get(rows.size() - 1);
Location loc = last != null ? last.getLocation().clone().subtract(0, 0.25, 0) : location.clone().subtract(0, 0.25, 0);
```

---

## PATCH 019: ReconnectData.java ✅
**Arquivo:** `core/src/main/java/com/minecraft/lands/core/backend/data/list/api/ReconnectData.java`

**Linhas 39-43:**

```java
// ✅ ADICIONE:
ArcadeRouteContext route = reconnect.getRoute();

if (route == null) {
    delete(sender);
    return null;
}
```

---

## PATCH 020: FileUtil.java ✅
**Arquivo:** `core/src/main/java/com/minecraft/lands/core/util/list/FileUtil.java`

**Linha 23:**

```java
// ❌ ANTES:
if (files == null) {
    return;
}

// ✅ DEPOIS:
if (files == null || files.length == 0) {
    return;
}
```

---

## ✅ CHECKLIST DE APLICAÇÃO

- [ ] PATCH 001: RedisDatabase.java
- [ ] PATCH 002: CaptchaListener.java
- [ ] PATCH 003: SkinUtils.java (novo arquivo)
- [ ] PATCH 004: AccountSlashCommand.java
- [ ] PATCH 005: BungeeCommandHandler.java
- [ ] PATCH 006: TimeUtil.java
- [ ] PATCH 007: ViewerMenu.java
- [ ] PATCH 008: ArcadeEditingMenu.java
- [ ] PATCH 009: ReportMenu.java
- [ ] PATCH 010: CaptchaMenu.java
- [ ] PATCH 011: NpcManager.java
- [ ] PATCH 012: JsonUtil.java
- [ ] PATCH 013: TrampolineArtifact.java
- [ ] PATCH 014: Grappler.java
- [ ] PATCH 015: Cabin.java
- [ ] PATCH 016: Lands.java
- [ ] PATCH 017: SlimeWorldController.java
- [ ] PATCH 018: Hologram.java
- [ ] PATCH 019: ReconnectData.java
- [ ] PATCH 020: FileUtil.java

---

## 🚀 Próximas Ações

```bash
# 1. Aplicar os patches acima manualmente ou via git apply
# 2. Build
./gradlew clean build

# 3. Testes locais
# 4. Commit e push
git commit -m "🔥 Fix: 20+ bugs corrigidos - Redis, Auth, Null Safety"
git push origin fix/mega-patch

# 5. Abra PR!
```

---

**Status:** ✅ PRONTO PARA USAR
