# HFGO Ghost 👻

O **HFGO Ghost** é um driver experimental para SteamVR desenvolvido para explorar uma solução alternativa para jogos VR no Oculus Go, como **Gorilla Tag (GTAG)** e **Gilla**.

O driver cria um controle virtual adicional, identificado como a mão esquerda, com posição fixa em `(0, 0, 0)`. Ele não possui rastreamento independente nem imita os movimentos do controle físico.

### 💡 Motivação

Em alguns jogos, como GTAG e Gilla, pode acontecer de uma mão permanecer no chão enquanto a outra acompanha os movimentos do jogador. Isso ocorre porque o Oculus Go possui apenas um controle físico rastreável.

O HFGO Ghost experimenta uma abordagem diferente: adicionar um segundo dispositivo lógico ao SteamVR, permitindo que o jogo reconheça uma segunda mão, mesmo que ela ainda não tenha rastreamento próprio.

### ⚙️ Funcionamento atual

- Cria um controle virtual adicional no SteamVR.
- Identifica o dispositivo como mão esquerda.
- Mantém sua posição fixa em `(0, 0, 0)`.
- Funciona junto ao controle físico do Oculus Go.

### ⚠️ Limitações

- Não rastreia movimentos da segunda mão.
- Não reproduz os movimentos do controle físico.
- Não oferece rastreamento 6DoF.
- A posição fixa pode fazer a mão virtual permanecer no chão ou em outro ponto inadequado, dependendo do jogo.

**Status:** Experimental. Em desenvolvimento.

### ‼ Observações 

a melhor coisa para você usar com esse driver, é o driver IVRY, que deixa voce mudar a altura do personagem, ajudando a recentralizar onde o controle vai ficar, mas versões futuras provavelmente terão isso para outros launchers de SteamVR para o Oculus Go, como ALVR

### 📜 Licença e créditos

O HFGO Ghost é baseado no exemplo simplecontroller do projeto OpenVR, desenvolvido pela Valve Corporation.

O código original do OpenVR é distribuído sob a licença BSD 3-Clause.

Modificações, adaptações e redistribuições são permitidas conforme os termos dessa licença, desde que os avisos de copyright, as condições e o aviso de isenção de responsabilidade sejam preservados.

Modificações da comunidade

A comunidade é bem-vinda para estudar, modificar, adaptar e contribuir com o HFGO Ghost.

Créditos: Valve Corporation — OpenVR SDK.

Licensa original da OpenVR: https://github.com/ValveSoftware/openvr/blob/master/LICENSE 
