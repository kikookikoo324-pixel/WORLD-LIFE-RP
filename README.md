# WORLD LIFE RP — projeto Godot 4 + backend de desenvolvimento

## Abrir no PC
1. Instale Godot 4.x (versão estável) e extraia o ZIP.
2. No Project Manager, escolha **Importar** e selecione `WORLD_LIFE_RP/project.godot`.
3. Abra o projeto e pressione F6/F5 para executar `WestCity.tscn`.
4. Controles: WASD/setas para andar, mouse para olhar, V para trocar câmera.

## Abrir no Android
- Para desenvolvimento, abra o projeto no Godot em um computador e exporte para Android/Web conforme o destino.
- Para jogar no Chrome, use o preset Web e hospede a pasta exportada inteira em HTTPS com suporte a WebAssembly e MIME types corretos.
- Os controles direcionais na tela já existem no protótipo. A exportação Web ainda precisa ser validada em aparelho real.

## Conta online e backend
O HUD tem a ação **Configurar servidor HTTPS**. Ela aceita apenas URL `https://`. O backend em `server/main.py` é uma base de desenvolvimento em Python 3.11+ e SQLite; ele ainda precisa ser hospedado por você em um servidor com domínio e HTTPS.

Execução local de desenvolvimento (não serve para login online no Chrome fora do computador):

```bash
cd server
python3 main.py
```

A API escuta em `127.0.0.1:8080`. Para produção, configure proxy HTTPS (Caddy/Nginx), `WORLD_LIFE_CORS_ORIGIN` com a origem do jogo e `WORLD_LIFE_DB` em armazenamento persistente. Não exponha HTTP puro à internet.

### Fluxo online
1. Hospede a API e configure HTTPS.
2. No jogo, toque em **Configurar servidor HTTPS** e informe a URL pública da API.
3. Crie a conta e depois entre; crie uma personagem única.
4. Dinheiro, banco, emprego e compras usam a resposta do servidor no modo online. Perfil local é somente teste offline.

## Testes automatizados do backend

```bash
python3 -m unittest discover -s tests -v
```

## Regras preservadas
West City continua sendo a cidade inicial; mapa visual com 35 casas, 10 lojas de armas e 7 postos; hospital, polícia, exército, presídio, duas facções, duas máfias separadas, famílias, mercados e concessionária estatal. Uma personagem por conta. Administração autoriza líderes e aprova candidaturas. O dinheiro privado não é consultável por funções do governo. Não foi criada autoescola nem adicionada cidade futura ao mapa inicial.

## Limitações reais
O projeto continua em desenvolvimento: mapa e personagem são protótipos; veículos são básicos; ainda não existe multiplayer em tempo real, sincronização de avatares, chat, interiores, inventários, empregos com tarefas no mapa, veículos finais, animações/sons, exportação Web validada ou link público. A API não é uma implantação de produção auditada.
