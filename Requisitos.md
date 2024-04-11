# Requisitos
## Requisitos de Usuário

### Must have
> UR-1 Como usuário, eu quero fazer upload automático das minhas fotos de viagem para que nenhum registro seja perdido

### Should have
> UR-2 Como responsável pelo impressão de álbuns, eu quero listar todos os albuns a serem impressos para planejar a ocupação das impressos

### Could have
> UR-3 Como usuário, eu quero reconhecimento facial das pessoas nas minhas mídias para organizar as minhas fotos

### Would have


## Requisitos de Sistema
### Requisitos Funcionais

|RQF-01|Sincronização|
|-|-|
|Função| Sincronizar mídia de dispositivo móvel|
|Descrição| Durante uma viagem, todas as novas mídias geradas pelo usuário devem ser enviadas ao servidor para seleção e processamento |
|Entradas| Fotos, Vídeos e Áudios|
|Origem| Dispositivo móvel do usuário|
|Saídas|Arquivos no servidor; Metadata padronizada (geolocalização, data, hora, pessoas na foto) |
|Destino| Servidores da AI Solution|
|Ação| A cada 15 minutos são listadas as mídias no aplicativo. Esta lista é comparada com uma lista de mídias sincronizadas com o servidor. Caso novos arquivos sejam detectados, estes são enviados para o servidor. |
|Pré-condição| Aviso de viagem ativado; Novas mídias geradas|
|Pós-condição| Aviso de `mídia sincronizada` é exibido na tela. |
|Efeitos Colaterais| Maior consumo do pacote de dados; Maior consumo de Bateria |



|RQF-XX|Template|
|-|-|
|Função| Sincronizar mídia de dispositivo móvel|
|Descrição||
|Entradas||
|Origem||
|Saídas||
|Destino||
|Ação||
|Pré-condição||
|Pós-condição||
|Efeitos Colaterais||


## Requisitos Não-Funcionais
> RQNF-01 O app deve funcionar em iOS e Android. [Portabilidade]

> RQNF-02 O app deve autenticar o usuário por biometria [Segurança]

> RQNF-03 O app não deve consumir mais do que 2GB mensais do pacote de dados [Desempenho]

> RQNF-04 O app deve deve reconhecer as pessoas em fotos em até 10 segundos [Velocidade; Desempenho]


## Matriz de Rastreabilidade
||UR-1|UR-2|UR-3|
|-|-|-|-|
|RQF-01|X|||
|RQF-01||X||
|RQNF-01||||
|RQNF-02||||
|RQNF-03||||
|RQNF-04|||x|