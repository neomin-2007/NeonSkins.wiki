### 🧰 Métodos da API

## 🎭 applySkin(Player player, String skinId, String texture, String signature)

Aplica uma skin ao jogador usando diretamente a textura e assinatura base64.

**Parâmetros:**

- `player`: o jogador que receberá a skin  
- `skinId`: identificador da skin (pode ser qualquer nome/ID)  
- `texture`: valor Base64 da textura da skin  
- `signature`: assinatura da textura (também em Base64)

**Exemplo:**

```java
skinAPI.applySkin(player, "cool_skin", "base64_texture", "base64_signature");
```

## 🌐 applySkin(Player player, String nickOrURL)

Aplica uma skin ao jogador a partir de um nick Mojang ou URL de uma skin.

> Internamente, a API tentará aplicar a skin via Mojang ou via MineSkin.

**Parâmetros:**

- `player`: o jogador alvo  
- `nickOrURL`: nome de usuário Minecraft (ex: `Notch`) ou URL da skin

**Exemplo:**

```java
skinAPI.applySkin(player, "Notch");
skinAPI.applySkin(player, "https://mineskin.eu/skin/12345");
```

## 🆔 getSkinFromID(String skinId)

Obtém uma skin armazenada no cache do plugin a partir de seu ID.

**Retorno:**

    Pair<String, String> com texture e signature

**Exemplo:**

```java
Pair<String, String> skinData = skinAPI.getSkinFromID("cool_skin");
String texture = skinData.getLeft();
String signature = skinData.getRight();
```

## 👤 getPlayerSkin(String key)

Retorna a textura e a assinatura da skin associada a um jogador.

**Parâmetros:**

    key: UUID ou nome do jogador

**Retorno:**

    Pair<String, String> com texture e signature

**Exemplo:**

```java
Pair<String, String> playerSkin = skinAPI.getPlayerSkin("playerUUID");
```