# Prumo

**Rotina e finanças pessoais no prumo.** App Android que junta organização financeira (contas, cartão, orçamento e metas) e rotina (tarefas e hábitos) num só lugar.

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white)
![Android](https://img.shields.io/badge/Android-10%2B-3DDC84?logo=android&logoColor=white)

> 🚧 Projeto em desenvolvimento ativo. A primeira versão será publicada na Google Play, e novas funções chegam em atualizações a cada ~2 semanas.

---

## Sobre

O Prumo nasceu de uma necessidade pessoal: controlar gastos sem planilha e organizar a rotina sem precisar de vários apps diferentes. A ideia é ter um app simples de usar no dia a dia, que funcione offline e mantenha os dados no próprio aparelho.

## Funcionalidades

### Versão 1.0 (lançamento)
- [ ] Várias contas (banco, carteira, poupança) com saldo próprio
- [ ] Categorias e subcategorias de receitas e despesas
- [ ] Lançamento de receitas, despesas e transferências entre contas
- [ ] Extrato com filtros e saldo do mês
- [ ] Tema claro e escuro
- [ ] Português e inglês

### Próximas atualizações
| Versão | Novidade |
| --- | --- |
| 1.1 | Cartão de crédito com faturas e compras parceladas |
| 1.2 | Contas fixas e lembretes de vencimento |
| 1.3 | Orçamento mensal por categoria, com alertas |
| 1.4 | Bloqueio por biometria e backup manual |
| 1.5 | Tarefas com subtarefas e tela Hoje |
| 1.6 | Calendário e resumo do dia |
| 1.7 | Hábitos (dias específicos, X vezes por semana, com quantidade) |
| 1.8 | Relatórios e mapa de calor dos hábitos |
| 1.9 | Metas de economia |
| 2.0 | Assistente com IA para lançar gastos por texto ou foto e tirar dúvidas |

## Tecnologias

| Área | Tecnologia |
| --- | --- |
| Linguagem | Kotlin |
| Interface | Jetpack Compose + Material 3 |
| Arquitetura | MVVM + Clean Architecture (camadas `data`, `domain`, `ui` por funcionalidade) |
| Assíncrono | Coroutines + Flow / StateFlow |
| Banco de dados | Room |
| Preferências | DataStore |
| Injeção de dependência | Hilt (a partir da 1.1) |
| Navegação | Navigation Compose |
| Monitoramento | Firebase Crashlytics |
| Testes | JUnit, Turbine, Compose UI Test |

## Arquitetura

```
Interface (Compose)  →  ViewModel  →  Domínio (casos de uso)  →  Repositórios  →  Room / DataStore
```

Cada camada só conhece a camada de baixo. As regras de negócio (cálculo de fatura, parcelas, orçamento) ficam no domínio, em Kotlin puro, o que facilita os testes.

Algumas decisões de projeto:
- **Valores em centavos (`Long`)**, nunca em `Double`, para evitar erros de arredondamento com dinheiro.
- **Saldo calculado, não armazenado**, para nunca ficar dessincronizado com os lançamentos.
- **Offline e local**: os dados financeiros ficam no aparelho do usuário.

## Como rodar

Pré-requisitos: Android Studio (versão estável mais recente) e um aparelho ou emulador com Android 10 ou superior.

```bash
git clone https://github.com/KauannGabriel/prumo
```

1. Abra a pasta no Android Studio e aguarde o Gradle sincronizar.
2. Selecione um aparelho ou emulador.
3. Clique em **Run ▶**.

## Capturas de tela

_Em breve._

## Autor

**Kauan Gabriel**, estudante de Análise e Desenvolvimento de Sistemas e desenvolvedor Android.

- GitHub: [@KauannGabriel](https://github.com/KauannGabriel)
- LinkedIn: [kauann-gabriel](https://www.linkedin.com/in/kauann-gabriel)
- Portfólio: [kauanngabriel.github.io](https://kauanngabriel.github.io)

## Licença

© 2026 Kauan Gabriel. Todos os direitos reservados. O código está disponível para leitura e estudo, mas não pode ser copiado, redistribuído ou usado comercialmente sem autorização.
