# Instruções do Copilot — MMXD Source

## Contexto do projeto

Este é um projeto Unity 2020.3 com código-fonte de Mega Man X DiVE Offline 1.0.0 (Steam), usado também como referência para um fan game e para extração/inspeção de assets. O código de gameplay principal fica em `Assets/Scripts/Assembly-CSharp/`; bibliotecas e sistemas auxiliares aparecem em subpastas dessa árvore. Não presuma que o projeto esteja pronto para executar ou compilar fora do ambiente e das dependências originais.

## Gameplay: IA de inimigos e chefes

A IA é implementada principalmente como máquinas de estados finitos (FSMs) em controladores C#, e não como uma única árvore de comportamento centralizada. Há lógica compartilhada nas classes-base e comportamentos específicos por inimigo ou chefe. Muitos controladores recebem atualizações pela infraestrutura `ILogicUpdate`/`IManagedUpdateBehavior` e `UpdateManager`; procure `LogicUpdate`, `UpdateFunc` e `LateUpdateFunc` além dos callbacks padrão do Unity.

### Inimigos comuns

- `EnemyControllerBase.cs` é a base dos inimigos: mantém estado e temporizador de IA (`AiState`, `AiTimer`), dados do inimigo (`MOB_TABLE`), alvo, movimentação, sincronização de estado e APIs para patrulha. `UpdateAIState()` interpreta `EnemyData.s_AI` como `AI_STATE` (`mob_001` a `mob_010`). A lógica concreta desses modos pode estar nas classes derivadas — não conclua que a enumeração, sozinha, descreve seu comportamento.
- `EnemyHumanController.cs` contém a FSM reutilizável de inimigos humanoides, com estados como `Idle`, `Walk`, `Dash`, `Jump`, `Hurt`, `Summon` e `Skill0`–`Skill7`. Em `LogicUpdate()`, escolhe/altera o alvo, decide aproximação, ataque e recarga; os métodos de estado também cuidam de animação, mira e disparo. A seleção do modo de IA pode alterar patrulha e decisões de movimento.
- `Em001Controller.cs` é uma implementação reutilizável de inimigo não humanoide: escolhe uma rotina `AI_mob_001`/`AI_mob_002` a partir de `EnemyData.s_AI` e executa uma FSM própria (`INIT`, `IDLE`, `RUN_LOOP`, preparação/execução de habilidade, dano e morte). `EM003_Controller.cs` é um exemplo concreto que sobrescreve essas rotinas e reage a jogadores usando sensores direcionais.
- Muitos scripts `EM...Controller.cs` implementam ou especializam comportamentos de inimigos. Não assuma que todo arquivo com prefixo `EM` usa a mesma base ou padrão; confira herança, estados e métodos de atualização.
- `StageLib/StageEnemy.cs` representa o ponto/configuração do inimigo no estágio: instancia o inimigo, aplica posição/orientação, intervalo de IA e parâmetros, e transmite caminho de patrulha e configurações customizadas ao controlador. A lógica da patrulha efetiva é delegada a `SetPatrolPath()`/classes derivadas.
- `EnemyAutoAimSystem` e utilitários de sensores dão suporte à aquisição de alvo; a seleção de jogador mais próximo aparece, por exemplo, em `GetClosetPlayer()`.

### Chefes

- `BOSS_ControllerBase.cs` fornece uma base simples para chefes, com estados de espera, dano e morte, atualização de animação e uma escolha de estado aleatória. É apenas uma implementação-base; não representa a IA de todos os chefes.
- A maior parte da lógica dos chefes está em controladores específicos `BS...Controller.cs` e em alguns controladores especiais, como `Boss01Controller.cs`. Esses scripts definem enums `MainStatus`/`SubStatus`, fazem a transição por animações, temporizadores e condições de combate e acionam habilidades/projéteis. Exemplos: `Boss01Controller` escolhe entre ataques quando termina a animação de repouso; `BS003_Controller` alterna habilidades e pode usar alvos de evento para prever ataques.
- Em modos de rede, alguns controladores deixam o host escolher o próximo estado e sincronizam status/alvo com os demais clientes. Ao alterar a IA, preserve o caminho de sincronização (`UpdateStatus`, `RegisterSendAndRun`, `StageUpdate`) existente no controlador.

### Como investigar ou alterar a IA

1. Comece pela classe concreta anexada ao prefab/inimigo e siga a herança até a classe-base; confirme também os dados `MOB_TABLE`/`s_AI` e os componentes configurados no prefab/estágio.
2. Localize enums de estado, `SetStatus`, `LogicUpdate`/`UpdateFunc` e os callbacks de animação. Transições podem depender de `normalizedTime`, temporizadores, colisões, recarga de armas ou eventos do estágio.
3. Verifique spawn, alvo, patrulha e sincronização em `StageLib/StageEnemy.cs`, `EnemyControllerBase.cs` e na classe concreta antes de mudar apenas a rotina de ataque.
4. Mantenha comportamentos específicos no controlador adequado e preserve pooling, animações, projéteis, colisores e sincronização multiplayer ao editar.
5. O código presente é extenso e alguns arquivos podem conter artefatos de descompilação. Trate nomes/estrutura como pistas, não como documentação perfeita; valide chamadas e dados relacionados no próprio código.
