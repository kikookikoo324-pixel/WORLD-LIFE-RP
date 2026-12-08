# WORLD LIFE RP — Especificação aprovada

## Objetivo
Desenvolver um jogo de roleplay 3D para Android e PC. A etapa atual de teste é Android, usando o navegador Chrome por link HTTPS. O projeto deve permanecer leve para aparelhos modestos.

## Regras e escopo aprovados
- Uma personagem por conta.
- Primeira cidade: West City.
- Quantidade do mapa inicial: 35 casas, 10 lojas de armas e 7 postos.
- Estruturas: hospital, polícia, exército, presídio, duas facções, duas máfias separadas, famílias, mercados e concessionária estatal.
- Líderes de organizações são autorizados somente pela administração.
- Recrutamento depende de aprovação e atribuição de cargos.
- O dinheiro privado dos jogadores não pode ser acessado pelo governo.
- Não criar autoescola.
- Não alterar nem ampliar as regras sem pedido explícito.

## Cidades futuras previstas
Neo Tokyo, Costa Bella e Alpine City. Não fazem parte do mapa jogável inicial.

## Estado técnico real do pacote
O código atual é um protótipo Godot 4: personagem 3D básico, movimentação, câmera em primeira/terceira pessoa, controles direcionais na tela e blockout de West City com os quantitativos acima.

Ainda não estão implementados: multiplayer/servidor, contas e autenticação, salvamento em nuvem, economia funcional, veículos dirigíveis, sistemas funcionais de organizações/recrutamento/cargos, interfaces finais e publicação. As estruturas do mapa são representações visuais, não sistemas interativos completos.

## Etapas técnicas necessárias
1. Validar e corrigir a execução do protótipo no Godot 4.
2. Implementar os sistemas de jogo definidos nesta especificação sem mudar as regras.
3. Implementar backend autoritativo para contas, personagens, persistência, multiplayer e economia; validar permissões no servidor.
4. Implementar interfaces e interações dos locais e organizações aprovados.
5. Testar desempenho e compatibilidade Android.
6. Exportar Web, hospedar em HTTPS e validar o link público no Chrome Android.

## Segurança e integridade das regras
- O servidor deve validar transações e permissões; o cliente não decide saldos nem cargos.
- A administração é a única autoridade para autorizar líderes de organizações.
- Dados privados financeiros não devem ser expostos às funções do governo.
- Deve existir somente um personagem associado a cada conta.
