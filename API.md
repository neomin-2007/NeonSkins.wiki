### 📦 Obtendo a Instância da API
```java

    private NeonSkins neonSkins;

    public void registerNeonSkins() {
        RegisteredServiceProvider<Administrator> rsp = getServer().getServicesManager().getRegistration(NeonSkins.class);
        if (rsp != null) {
            neonSkins = rsp.getProvider();
            getLogger().info("§aNeonSkins encontrado! Conectado com sucesso.");
        } else {
            getLogger().severe("§cNeonSkins não encontrado. Verifique se o plugin está instalado.");
            Bukkit.getPluginManager().disablePlugin(this);
            return;
        }
    }

NeonSkinAPI skinAPI = new NeonSkinAPI(neonSkins);
```

---

### 🎭 applySkin(Player player, String skinId, String texture, String signature)
Aplica uma skin ao jogador usando dados de textura e assinatura específicos.

**Parâmetros:**
- `player`: Jogador que receberá a skin
- `skinId`: Identificador único da skin (usado para cache)
- `texture`: Dados da textura em Base64
- `signature`: Assinatura criptográfica da textura

**Retorno:** `boolean` - `true` se aplicado com sucesso

**Exemplo:**
```java
NeonSkinAPI api = neonSkinsPlugin.getAPI();
boolean success = api.applySkin(player, "custom_skin_001", 
    "ewogICJ0aW1lc3RhbXAiIDog...", // texture base64
    "MEUCIQCx7QN8Kz7V9..."        // signature base64
);

if (success) {
    player.sendMessage("§aSkin aplicada com sucesso!");
} else {
    player.sendMessage("§cFalha ao aplicar a skin.");
}
```

**Validações:**
- Verifica se o player não é `null`
- Confirma que texture e signature não estão vazios
- Retorna `false` para parâmetros inválidos

---

### 🌐 applySkin(Player player, String nickOrURL)
Aplica uma skin usando nickname do Minecraft ou URL de skin.

**Parâmetros:**
- `player`: Jogador alvo
- `nickOrURL`: Nome de usuário Minecraft ou URL da skin

**Retorno:** `boolean` - `true` se pelo menos um provedor teve sucesso

**Sistema de Fallback:**
1. **Primeira tentativa**: Mojang API (nickname oficial)
2. **Segunda tentativa**: MineSkin API (URLs e backup)

**Exemplos:**
```java
// Aplicar skin por nickname
boolean success1 = api.applySkin(player, "Notch");

// Aplicar skin por URL do MineSkin
boolean success2 = api.applySkin(player, "3110d0a38eb64a3aaf33225719c2f855");
```

**URLs Suportadas:**
- Nicks oficiais do Minecraft
- Links do MineSkin.eu
- URLs diretas para imagens PNG (64x64 ou 64x32)
- NameMC e outros serviços compatíveis

---

### 🆔 getSkinFromID(String skinId)
Recupera uma skin do cache usando seu identificador.

**Parâmetros:**
- `skinId`: ID único da skin no cache

**Retorno:** `Pair<String, String>` - Par com texture (esquerda) e signature (direita)

**Exemplo:**
```java
Pair<String, String> skinData = api.getSkinFromID("custom_skin_001");

if (skinData != null) {
    String texture = skinData.getLeft();
    String signature = skinData.getRight();
    
    // Reutilizar a skin em outro jogador
    api.applySkin(anotherPlayer, "reused_skin", texture, signature);
} else {
    System.out.println("Skin não encontrada no cache");
}
```

---

### 👤 getPlayerSkin(String key)
Obtém os dados de skin de um jogador específico.

**Parâmetros:**
- `key`: UUID do jogador ou nome de usuário

**Retorno:** `Pair<String, String>` - Texture e signature do jogador

**Exemplo:**
```java
// Por UUID
String playerUUID = player.getUniqueId().toString();
Pair<String, String> playerSkin = api.getPlayerSkin(playerUUID);

// Por nome
Pair<String, String> playerSkin2 = api.getPlayerSkin("Steve");

if (playerSkin != null) {
    String texture = playerSkin.getLeft();
    String signature = playerSkin.getRight();
    
    // Usar os dados conforme necessário
    processPlayerSkin(texture, signature);
}
```

---

### 🔍 getSkinPlayer(String key)
Retorna o objeto completo `SkinPlayer` com todos os dados do jogador.

**Parâmetros:**
- `key`: Chave de identificação (UUID ou nome)

**Retorno:** `SkinPlayer` - Objeto com dados completos do jogador

**Exemplo:**
```java
SkinPlayer skinPlayer = api.getSkinPlayer(player.getUniqueId().toString());

if (skinPlayer != null) {
    String texture = skinPlayer.getTexture();
    String signature = skinPlayer.getSignature();
    // Outros dados específicos do SkinPlayer
    
    System.out.println("Dados do jogador carregados: " + skinPlayer.toString());
}
```

---

### 💾 updateToCache(String key, SkinPlayer skinPlayer)
Atualiza os dados de um jogador no cache em memória.

**Parâmetros:**
- `key`: Chave de identificação do jogador
- `skinPlayer`: Objeto com os dados atualizados

**Retorno:** `boolean` - `true` se a atualização foi bem-sucedida

**Exemplo:**
```java
SkinPlayer skinPlayer = new SkinPlayer();
skinPlayer.setTexture("nova_textura_base64");
skinPlayer.setSignature("nova_assinatura");

boolean cached = api.updateToCache(player.getUniqueId().toString(), skinPlayer);
if (cached) {
    System.out.println("Cache atualizado com sucesso");
}
```

---

### 🗄️ updateToDatabase(String key, SkinPlayer skinPlayer)
Atualiza os dados do jogador tanto no cache quanto no banco de dados.

**Parâmetros:**
- `key`: Identificador do jogador
- `skinPlayer`: Dados atualizados

**Retorno:** `boolean` - `true` se cache E database foram atualizados

**Processo:**
1. Atualiza o cache em memória
2. Se sucesso, persiste no banco de dados
3. Retorna `false` se qualquer etapa falhar

**Exemplo:**
```java
SkinPlayer updatedPlayer = new SkinPlayer();
updatedPlayer.setTexture(newTexture);
updatedPlayer.setSignature(newSignature);

boolean saved = api.updateToDatabase(playerKey, updatedPlayer);
if (saved) {
    player.sendMessage("§aDados salvos permanentemente!");
} else {
    player.sendMessage("§cErro ao salvar no banco de dados.");
}
```