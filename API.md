### 🧰 Métodos da API

## 🎭 `applySkin(Player player, String skinId, String texture, String signature)`

Aplica uma skin ao jogador usando diretamente a textura e assinatura base64.

#### Parâmetros:

- `player`: o jogador que receberá a skin  
- `skinId`: identificador da skin (pode ser qualquer nome/ID)  
- `texture`: valor Base64 da textura da skin  
- `signature`: assinatura da textura (também em Base64)

#### Exemplo:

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