## 🧰 Métodos da API

### 🎭 applySkin(Player player, String skinId, String texture, String signature)
Aplica uma skin ao jogador usando diretamente a textura e assinatura base64.

**Parâmetros:**
- `player`: O jogador que receberá a skin
- `skinId`: Identificador único da skin (pode ser qualquer nome/ID personalizado)
- `texture`: Valor Base64 da textura da skin
- `signature`: Assinatura criptográfica da textura (também em Base64)

**Retorno:** `boolean` - `true` se a aplicação foi bem-sucedida

**Exemplo:**
```java
boolean success = skinAPI.applySkin(player, "cool_skin", "base64_texture", "base64_signature");
if (success) {
    player.sendMessage("§aSkin aplicada com sucesso!");
}
```

**Exceções:**
- `IllegalArgumentException`: Parâmetros inválidos
- `SkinApplyException`: Erro na aplicação da skin

---

### 🌐 applySkin(Player player, String nickOrURL)
Aplica uma skin ao jogador a partir de um nick Mojang ou URL de uma skin.

> **Nota:** Internamente, a API tentará aplicar a skin via Mojang API ou MineSkin automaticamente.

**Parâmetros:**
- `player`: O jogador alvo
- `nickOrURL`: Nome de usuário Minecraft válido ou URL da skin

**Retorno:** `CompletableFuture<Boolean>` - Execução assíncrona

**Exemplos:**
```java
// Aplicando skin por nick
skinAPI.applySkin(player, "Notch").thenAccept(success -> {
    if (success) {
        player.sendMessage("§aSkin do Notch aplicada!");
    }
});

// Aplicando skin por URL
skinAPI.applySkin(player, "https://mineskin.eu/skin/12345");

// Aplicando skin de URL personalizada
skinAPI.applySkin(player, "https://example.com/my-skin.png");
```

**URLs Suportadas:**
- MineSkin.eu
- URLs diretas para imagens PNG
- NameMC links
- Minecraft.net profiles

---

### 🆔 getSkinFromID(String skinId)
Obtém uma skin armazenada no cache do plugin a partir de seu ID.

**Parâmetros:**
- `skinId`: Identificador único da skin no cache

**Retorno:** `Pair<String, String>` - Par contendo texture (esquerda) e signature (direita)

**Exemplo:**
```java
Pair<String, String> skinData = skinAPI.getSkinFromID("cool_skin");
if (skinData != null) {
    String texture = skinData.getLeft();
    String signature = skinData.getRight();
    
    // Usar os dados conforme necessário
    skinAPI.applySkin(anotherPlayer, "cool_skin", texture, signature);
}
```

**Retorno Nulo:** Retorna `null` se a skin não existir no cache

---

### 👤 getPlayerSkin(String key)
Retorna a textura e assinatura da skin associada a um jogador.

**Parâmetros:**
- `key`: UUID do jogador ou nome de usuário

**Retorno:** `Pair<String, String>` - Par com texture e signature

**Exemplos:**
```java
// Por UUID
Pair<String, String> playerSkin = skinAPI.getPlayerSkin("550e8400-e29b-41d4-a716-446655440000");

// Por nome
Pair<String, String> playerSkin = skinAPI.getPlayerSkin("Steve");

if (playerSkin != null) {
    String texture = playerSkin.getLeft();
    String signature = playerSkin.getRight();
}
```

---