### 🌐 applySkin(Player player, String nickOrURL)

Aplica uma skin ao jogador a partir de um nick Mojang ou URL de uma skin.

> Internamente, a API tentará aplicar a skin via Mojang ou via MineSkin.

**Parâmetros:**

- `player`: o jogador alvo  
- `nickOrURL`: nome de usuário Minecraft (ex: `Notch`) ou URL da skin

**Exemplo:**

```java
skinAPI.applySkin(player, "Notch");
skinAPI.applySkin(player, "https://mineskin.eu/skin/12345");