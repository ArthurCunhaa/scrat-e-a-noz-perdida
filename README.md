# Scrat e a Noz Perdida

![Capa do projeto](docs/capa.png)

Jogo 2D feito em **Python com Pygame** na disciplina de Algoritmos, no semestre 2025.2 (1º semestre de Ciência da Computação – UFMA).

O Scrat perdeu a sua noz e precisa recuperá-la. Para isso, tem que sobreviver a **5 fases** de bolas de neve que caem cada vez mais rápido. Entre uma etapa e outra, a história é contada em quadrinhos.

![Jogabilidade](docs/gameplay.gif)

## Telas

| História em quadrinhos | Fase 5 |
|---|---|
| ![História](docs/historia.png) | ![Fase 5](docs/fase5.png) |
| **Abertura** | **Final** |
| ![Abertura](docs/abertura.png) | ![Vitória](docs/vitoria.png) |

## Como foi feito

- **Máquina de estados**: abertura, menu, história inicial, fases e história final
- **Personagem animado** com sprite sheet e detecção de colisão
- **Dificuldade progressiva**: cada fase tem seu tempo e uma velocidade maior das bolas de neve, controladas por timers
- **Cronômetro por fase**, com tela de "atingido" para tentar de novo ou voltar ao menu
- **Música e efeitos sonoros** com `pygame.mixer`

## Como jogar

Requisitos: Python 3.8 ou superior e Pygame.

```bash
pip install pygame
python scrat_bolas_de_neve/scrat_bolas_de_neve.py
```

| Tecla | Ação |
|---|---|
| `J` | Começar o jogo (no menu) / tentar de novo |
| `Espaço` | Avançar a história |
| `←` `→` ou `A` `D` | Mover o Scrat |
| `M` | Voltar ao menu depois de ser atingido |

---

Projeto acadêmico, sem fins comerciais, com personagens inspirados no filme *A Era do Gelo*.
