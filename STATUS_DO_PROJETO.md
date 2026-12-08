# Status de implementação — atualização 08/12/2026

| Área | Estado |
|---|---|
| Projeto Godot 4 e mapa West City | Protótipo existente |
| 35 casas, 10 lojas de armas e 7 postos | Representação visual existente |
| Personagem, câmera e controles | Protótipo existente |
| Conta e personagem única | API online implementada; fluxo de cliente integrado (aguarda servidor HTTPS) |
| Dinheiro e banco | API autoritativa + chamadas do cliente integradas (aguarda servidor HTTPS) |
| Empregos e pagamentos | API com cooldown + chamadas do cliente integradas (aguarda servidor HTTPS) |
| Veículos | Compra online básica; condução ainda protótipo local |
| Organizações/candidaturas | API de candidatura e aprovação administrativa; gameplay incompleto |
| Autorização de líderes | Endpoint administrativo protegido |
| Presença de jogadores | Atualização/consulta periódica HTTP; não é multiplayer realtime |
| Multiplayer realtime | Não implementado |
| Exportação Web testada | Não concluída |
| Link público HTTPS | Não publicado |

## Validação desta atualização
- `python3 -m py_compile server/main.py tests/test_backend.py` — aprovado.
- `python3 -m unittest discover -s tests -v` — testes de integração HTTP para cadastro/login, personagem única, carteira, depósito, cooldown, candidatura, CORS e permissões administrativas.
- O Godot não está instalado neste ambiente; scripts GDScript e exportação Web ainda precisam ser abertos e testados no Godot 4.

**Não apresentar como jogo completo:** multiplayer realtime, avatares remotos, chat, persistência de mundo, interiores e interações finais, inventários, veículos finais, conteúdo de trabalho jogável, build Web testado e hospedagem pública ainda faltam.
