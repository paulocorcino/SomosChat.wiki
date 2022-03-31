# Documentação SomosChat Script

[texto]

### Variáveis

[texto explicativo]

```
%variavel% - Variável tipo sessao campo Texto ou Número
$variavel$ - Variável do sistema Texto ou Número
@@msg[n] - Retorna com mensagem template
@@arq[n] - Arquivo Galeria
@@img[n] - Arquivo Galeria
@@aud[n] - Arquivo Galeria
@@gim[n] - Agrupamento de Arquivos da Galeria
@@gaq[n] - Agrupamento de Arquivos da Galeria
@@vcd[uid] - Obtem o cartão do usuário
```

Quando é iniciado uma sessão o sistema cria 2 tipos de memórias:
1.  A memória permanente que armazena todas respostas do usuário;
2.  A memoria da cena, que armazena em tempo de execução da cena atual, na cena subsequente ela é recriada.

### Variáveis do Sistema

```
$session_id$ - Id da sessao 1337,
$service_id$ - Id do Serviço 1,
$user_id$ - User ID 3,
$service_tipo$ - tipo do serviço "W1",
$bot_name$ - Nome do Bot "Perbras Bot",
$bot_username$ - Nome do Bot "Perbras Bot",
$session_seq$ - Sequencia 3,
$story_ref$  - Story em execução "MNU"
$seq_cena$ - Cena atual 1,
$nome_cena$ - Nome da Cena atual Teste,
$nome_roteiro$ - Nome do roteiro atual Teste,
$user_from$ - Username do aplicativo "557199720787@c.us",
$user_name$ - Nome original do comunicador "Paulo Corcino",
$user_username$ - Usuário do aplicativo de comunicação "557199720787@c.us"
$user_ban$ - Se o usuario foi banido
$count_repeat$ - Numero de repetições da cena
$input$ - Valor de entrada
$data$ - Data de hoje em formato ISO 18/07/2020
$datahora$ - Data de hoje em formato ISO 18/07/2020 12:00
$dataiso$ - Data de hoje em formato ISO 20200718
$horaiso$ - Hora e minuto no formato 0712
$hora$ - Hora no formato 07
$diasemana$ - Dia da semana em formato númerico - 1 domingo a 7 sabado
$periododia$ - Infoma a saudação do dia em formato númerico - 1 manhã, 2 tarde e 3 noite
$user_data$ - Data de hoje em formato ISO 18/07/2020
$user_datahora$ - Data de hoje em formato ISO 18/07/2020 12':00
$user_dataiso$ - Data da ultima mensagem usuário em formato ISO 20200718
$user_horaiso$ - Hora e minuto do usuário no formato 0712
$user_hora$ - Hora do usuário no formato 07
$user_diasemana$ - Dia da semana do usuário em formato númerico - 1 domingo a 7 sabado
$user_periododia$ - Infoma a saudação do dia em formato númerico - 1 manhã, 2 tarde e 3 noite
```

### Variáveis de memória - Padrão

```
%user_id% - User ID 3,
%user_username% - Usuário do aplicativo de comunicação "557199999999@c.us",
%user_name% - Nome original do comunicador "Paulo Corcino"
%user_sessionid% - Id da sessao
%user_ban% - Se o Usuario foi Banido
%user_phone% - Telefone do usuario (whatsapp)
```

### Variáveis de memória - Tipo objeto

```
%binario% - Variaveis do tipo binário terão como conteúdo [objeto];[arquivo binário]
```
Caso utilize uma váriavel binário em uma saída, o objeto será enviado na mensagem.
```
%data% - Variaveis do tipo data terão o formato ISO [ano]-[mes]-[dia]T[hora]:[minuto]:[segundo]
```

### Variáveis - Extrair valor de atributos de textos em formato JSON

```
%variavel@atributo% - Permite obter valor de uma chave json armazenado em uma variavel, pode-se tambem gravar informação em estrutura json em memoria
```

[exemplo]

Variaveis Texto - Formtação

:unescape - Remove caracteres especiais
:1 .. :[n] - retorna o primeira palavra, [n] posição


Obter valores especiais

%data:data% - Obtem em formato iso inteiro 
%data:datahora% - Obtem em formato iso inteiro 
%data:dataiso% - Obtem em formato iso inteiro 
%data:dia% - Obtem o dia
%data:mes% - Obtem o mes
%data:ano% - Obtem o ano
%data:horaiso% - Obtem hora e minuto em inteiro
%data:hora% - Obtem hora
%data:diasemana% - Obtem dia da semana
%data:periododia% - Infoma a saudação do dia em formato númerico - 1 manhã, 2 tarde e 3 noite

Variáveis de atendimento

$atend_id$ - Id do atendimento
$atend_sit$ - Situação do Atendimento
$atend_grpnome$ - Nome do Grupo de Atendentes

%atend_id% - Id do atendimento
%atend_sit% - Situação do Atendimento
%atend_grpnome% - Nome do Grupo de Atendentes
%atend_posicao% - Número de pessoas na fila

%atend_nome% - Nome da Atendente, apenas quando inicia o atendimento
%atend_username% - usuario atendente

Operar Váriaveis

::mem("nome variavel","Valor") - Armazena valor na memoria da sessão
::var("nome variavel","Valor") - Armazena valor na memoria da cena
::clm() - Limpa a memoria da sessão

Operação Matemática

Resultado é armazenado na variavel $mthretorno$
Em caso de erro no calculo a variavel $mthretorno$ tem o valor erro

::mth([formula],[variavel memoria - opcional])

Se utilizar uma variavel na formula e a mesma não possuir valor, assume o valor padrão 0

Mensagens

::msg("Texto") - Envia mensagem de texto ao receptor
::msg("%var1% $varsis$ $input$") -  Exemplo com variaveis
::msg(@@msg12) -  Exemplo com mensagem do repositorio
::msg("[mensagem]",[variavel memoria - binário]) - Envio de arquivos
::msg("[mensagem]",[lat],[lon]) - Envio de localizacao

Saída

::out("Mensagem (Opcional)",{acoes})

Ações

{end} - Finaliza a sessão
{false} - Repete a entrada
{true} - Segue proxima sequencia
{#[cena]} - Salta para cena
{[storyboard]#[cena]} - Salta para Storyboard / Cena
{@[canal]} - Salta para atendimento

Operadores Lógicos

= - Igualdade
> ou >= - maior ou maior igual
< ou <= - menor ou menor igual
<> - diferente
ou - ou
e - e

Descisão

::se([operador][valor]?[se verdadeiro];[se falso])

Ignorar valores em validação

::ign("[valor1]";"[valor 2]";...)

Texto

::esq([variavel],[texto],[quantidade caracteres]) - Mostra sequencia de caracteres 

Controle de Acesso

Registrar o usuário na plataforma e armazena as variaveis de memoria para utilização nos proximos logins.

::reg([chave1],[chave2 (opcional)],[informe 1 para unico])

Em caso erro a variavel $reg_erro$ retorna 1
[!] Após registrar considerar a variável %login_[chave1]% = 1

Efetua o login

Caso seja sucesso a variavel %login_[chave1]% assume as situações.

-1 - Tem login, mas pendente chave2
0 - Não Logado
1 - Logado

Quando possui chave 2 a variavel %chave2_[chave1]% muda para o valor correspondente.

::lgn([chave1],[chave2 (opicional)])

Efetuar logoff

::lgf([chave1],[chave2 (opicional)])

Remover o registro do usuário

::urg([chave1],[chave2 (opicional)])

Atualizar dados do usuário

::set("[INFO]","[VALOR]")
::get("[INFO]","[VARIAVEL]")

Info

NOME
EMAIL
ENDERECO
BAIRRO
CIDADE
UF
CEP
CPF

Retorno

$set_retorno$ = 1 - Sucesso
$set_retorno$ = 1 - Sucesso


Formulários

Permite que o sistema crie um formulário preenchido com as respotas do bot, o retorno é armazenado nas variaveis de sistema $formguid$ $formurl$

::frm([cod forms])

Tabelas

Permitem armazenar o resultado das pesquisas para consultas futuras, retorna $tabretorno$ igual a 1 se ok.

::tab([cod tab],[mem ou var identificador],[mem ou var URL Externo (opcional)])

URL Externo - Permite referenciar algum link externo para exibição de informação na tabela

Sessão

Retorna na variavel $limitesessao$ se igual 1 está no limite ou 0 acima do limite determinado

::lmt()

API

%api_retorno% - Retorna o conteudo da API
$api_status$  - Se 1 processou normalmente, se 0 houve erro no carregamento

::api("Metodo","url",[debug (opcional)])

Utilize a variavel $count_repeat$ para controle de tentativas caso o retorno da API seja false

Retorno da API deve ser em formato Json com a seguinte estrutura

{
"bot_msg":"[mensagem - opcional]",
"bot_action": "[acao]", -- vide no topico as opção de ação, vazio é considerado sem ação
"bot_data": "[json]" , -- json com variaveis a serem armazenadas na sessao 
"bot_binary": "[variavel];[nome do arquivo com extensão];[base64]", - binário a ser transmitido (opcional)
"bot_location":"[lat],[lon]" - Envio de localização (Opcional)
} 

caso o retorno não esteja no padrão todo o conteudo retornado é armazenado em %api_retorno%.

PDF

Permite armazenar em memoria um arquivo em formato PDF

::pdf("[mem]","[nome]",[conteudo html ou url],[charset (opcional)],[orientacao (opcional)],[papel (opcional)])

chartset - ISO-8856, UTF-8 etc
orientação - P (Paisagem) ou R (Retrato) - padrão R
papel - A4, A3 ou Letter - padão Letter

BAN

Bane usuário por um tempo determinado.

::ban([limite tentativas],[tempo em minutos banimento],{acoes},[variavel ref (opcional)])

limite tentativas - Numero de tentativas antes de banir
tempo - Tempo para o banimento
{acoes} - direção
variavel - Variavel referencia para limite de tentativas, por padrão é utilizado $count_repeat$

Opção

::opc("[mem]",[cod lista],[num opc],[ir para],[ordem],[tp opcao],"[format]",[separador],"[opcao adicional]",[ir para adicional])

Esta função possibilita a criação de um menu de opções dinamico

Obrigatórios 

[mem] - nome da memoria onde será armazenado o resultado
[cod grupo lista] - Código de um grupo de lista
[ir para] - Informe {#n} - n cena ou demais tipos de ações de saída

Opcionais

[ordem] - 0 - cresc., 1 - decrecen. e 2 - aleatório
[tp opcao] - Tipo do valor campo opção, 0 númerico (1 - n) ou 1 - Nome 
[formato] - Formatação das opções utilize a identificação op para opção e txt para texto, exemplo. "*:op* - :txt" O sistema irá formatar com negrito entre as opções e um traço com o texto.
[separador] - Define 0 - quebrar linha, 1 - espaço ou 2 - virgula
[opcao adicional] - Escreve alguma opção adicional
[ir para adicional] - Informe {#n} - n cena ou demais tipos de ações de saída


Caixa de Mensagens (Rádio)

Permite receber mensagens livre dos contatos.

DE: cxmsg_de
Localidade: cxmsg_localidade
Para: cxmsg_para
Midia: cxmsg_midia
Msg: cxmsg_msg
TAG: cxmsg_tag

Ação Pré-definida

##CXMSG:(nao ha)


Legado

DE: radio_de
Localidade: radio_localidade
Para: radio_para
Midia: radio_midia
Msg: radio_msg
TAG: radio_tag

WS:integrapostradio

Opt-in ou Opt-out

Informe o campo optin_tag valores negativos serão considerados rejeição, são eles: não, nao, not, no e 0.

O valor informado em optin_tag será inserido como uma tag para filtragem da lista de comunicação caso necessário.

Ação Pré-definida
##OPTIN:[codigo lista]

Para confirmação através de link, insira na mensagem a variavel 
%optin_url:[codigo lista]%

Para confirmarção se usuario tem cadastro ativo
%optin_ativo:[codigo lista]%

Para opt-out informe o campo optin_tag valores negativos serão considerados rejeição para exclusão da lista, são eles: não, nao, not, no e 0.

Ação Pré-definida
##OPTOUT:[codigo lista]
)

Para confirmarção se usuario tem cadastro ativo
%optin_ativo:[codigo lista]%

Ações Pré-definidas

O sistema possui ações pré-definidas com o proposito além de tornar a plataforma dinâmica, a redução da necessidade de programação.
São elas:

##CXMSG    -> Caixa de Mensagens
##OPTIN    -> Opt-In
##OPTOUT   -> Opt-Out
##VLDIGUAL -> Validar - Se Igual
##VLDCPF   -> Validar - Se CPF
##VLDCNPJ  -> Validar - Se CNPJ
##VLDCEP   -> Validar - Se CEP
##VLDENTRE -> Validar - Se Entre
WS         -> WS (Legado)


Questionários

Permite criar questionários dinamicos

Ação Predefinida
##QUEST:ID do Questionario

Variaveis Obrigatórias

%quest_pergunta% - Armazena a pergunta a ser exibida
%quest_alternativa% - Armazena as respostas
%quest_seq% - Armazena a sequencia atual da pergunta
%quest_pontuacao% - Armazena a pontuação atual
%quest_media% - Armazena a pontuação media

Em campo informe a variavel quest_resposta

O campo Ir para é obrigatório, pois precisa informa o destino após conclusão do questionário

Tipo de Conteudo

Livre
 %campo% - campo nome

IA

Roteiro BOT

Cena BOT#1 - Sem Interação
Variáveis: %bot_msg% - Mensagem
	    %bot_go%  - Ir Para
	
Cena BOT#2 - Opções
Variáveis: %bot_msg% - Mensagem
	    %bot_opt% - Opções

Cena BOT#3 - Pergunta Ab texto
Variáveis: %bot_msg% - Mensagem
	    %bot_go%  - Ir Para

Cena BOT#4 - Pergunta Ab Num
Variáveis: %bot_msg% - Mensagem
	    %bot_go%  - Ir Para

Resposta do usuário: %bot_usu_resp%

0 Sem Interação seminteracao msgsi,irparasi
O Opções opcoes msgopt,opt1,desc1,irparaopt1
T Texto texto msgtxt,irparatxt
N Número num msgnum,irparanum
H Atendimento Humanizado atend
J Ir para irpara irpara5

ptt
audio
document
image
video

Novo SGA

Emitir senhas para atendimento

Váriaveis

Entrada dados

⦁	%sga_data% - Data a Emitir - se nulo considera hoje
⦁	%sga_hora% - Hora Emissao - se nulo condidera gerar no tempo limite
⦁	%sga_nome% - Nome da Pessoa
⦁	%sga_doc% - Documento Pessoa

Agendar a emissão senha

⦁	Ação Predefinida
⦁	##NOVOSGA:Modalidade;[acao]

Ação

⦁	Vazio - Agenda Senha
⦁	D - Obter datas
⦁	H - Obter os horários

Retorno

%sga_opthora% - Opção de horas
%sga_optdata% - Próximos 7 dias

Consultar agendamento / Deletar Agendamento

⦁	Ação Predefinida
⦁	##NOVOSGACONSULTA - Consulta Agendamento
⦁	##NOVOSGAELIMINA - Deletar Agendamento


%sga_modnome% - Modalidade Atendimento
%sga_temagenda% - Retorna 1 se tem agenda nas ações de consulta data e hora
%sga_erro% - se 1 existe erro / se 2 existe agendamento aberto
%sga_ret% - contem Json com info
⦁	%sga_ret@id% - id da emissao mensagem
⦁	%sga_ret@msg% - mensagem
⦁	%sga_ret@data_emissao% - data hora emissao
⦁	%sga_ret@data_agendado% - data hora agendado


Eventos - Chekin

eventobot

Ação Predefinida

##EVENTOCONSULTA

Variavel
	evento_chave - armazena a chave
	evento_acao - get (obtem evento)
	evento_erro -  retorna 1 se houver erro
	evento_gps - Retorna 1 se evento pede registro de GPS
	evento_cod - Código do Evento
	evento_recor - Evento é recorrente
	evento_list - evento lista

evento_gps_geo = Armazena localizacao


##EVENTOCHECKIN
# Variaveis para registrar
evento_matricula - Matricula
evento_estab - Estabelecimento (Opcional)
evento_nome - Nome
evento_empresa - Empresa

retorno
%%

::mem("evento_acao","checkin")
::se(%evento_gps%=1?::mem("evento_opc",4);::mem("evento_opc",5))

evento_gps

eventobot


Ober Endereço

https://nominatim.openstreetmap.org/reverse?lat=-12.378005667786569&lon=-38.3821877092123&format=json

{"place_id":172761362,"licence":"Data © OpenStreetMap contributors, ODbL 1.0. https://osm.org/copyright","osm_type":"way","osm_id":377152266,"lat":"-12.377933162587633","lon":"-38.38220194227589","display_name":"Rua das Violetas, Bairro Pioneiro, Catu, Microrregião de Catu, Região Geográfica Intermediária de Salvador, Bahia, Northeast Region, 48110000, Brazil","address":{"road":"Rua das Violetas","hamlet":"Bairro Pioneiro","city_district":"Catu","town":"Catu","municipality":"Microrregião de Catu","state_district":"Região Geográfica Intermediária de Salvador","state":"Bahia","region":"Northeast Region","postcode":"48110000","country":"Brazil","country_code":"br"},"boundingbox":["-12.3783132","-12.3776494","-38.3836773","-38.3807667"]}

Obter rota entre 2 pontos (http://project-osrm.org/docs/v5.5.1/api/?language=cURL#responses)

https://routing.openstreetmap.de/routed-car/route/v1/driving/-38.385720,-12.943120;-38.37870,-12.95290?overview=false&alternatives=true&steps=false

routed-car
routed-bike
routed-foot


Cielo Super Link

Websocket Padrão

acao - 'novo' / 'received'
atend_id - codigo de atendimento
atend_username - nome do atendente - inicial bot
atend_sit - Código situação de atendimento - 0 Bot, 2 Atendimento humano, 1 em espera, 3 em transferencia, 4 finalizado, -1 em fila offline
atend_grp - Id do grupo de atendimento


Tipo Mensagens
null - texto
 1 - Imagem / 
2 - Video / 
3 - Audio / 
4 - Documento / 
5 -  Localização



	message_text varchar(4096),
	hora varchar(6),
	received varchar(5),
	[message_binary] varchar(255),
	tp int,
	[user_name] varchar(255)

Em mensagem do tipo notificação, deve-se monitorar o recebimento da mensagem, caso não tenha ack "delivered", em 2 mensagens, condirar usuário possa ter o bloqueado 

Ethereum
Stellar - Stablecoin

API Chat

Url: webrunstudio/restSomosChat.rule?sys=BOT

http://localhost:8087/webrunstudio/restSomosChat.rule?sys=BOT

- Obter Token getToken - getToken

Body

{
    "action":"getToken",
    "chave":"A1346E40"
}

Retorno

{
    "status": true,
    "token": "4C5263BC-FEF3-4BD6-9E17-C441855F6BE1"
}

- Obter endPoint (WS) - getWS

Body

{
    "action":"getWS",
    "token":"4C5263BC-FEF3-4BD6-9E17-C441855F6BE1"
}

Retorno

{
    "status": true,
    "ws": "ws://localhost:8087/webrunstudio/WS211"
}

- Obter Canal - getCanal
 "token":"4C5263BC-FEF3-4BD6-9E17-C441855F6BE1",

- Obter Contatos Espera - getContatoEspera
 "token":"4C5263BC-FEF3-4BD6-9E17-C441855F6BE1",

- Obter Contatos Atendimento - getContatoAtendimento
 "token":"4C5263BC-FEF3-4BD6-9E17-C441855F6BE1",

- Obter Binário - getBinario
 "arquivo":"userimage@1@8@04F0932A02E34E58AD3E"

- Obter situação do atendimento - getAtendimentoStatus

- Obter Chat Inicial - getMensagem
 "atendimento_id": "202010000010"

 "atendimento_id": "202010000010"
- Iniciar Atendimento - setAtendimento

- Encerrar Atendimento - setFimAtendimento
 "atendimento_id": "202010000010"

- Enviar mensagem - setMensagem
mensagem
tipo_mensagem - 1 - imagem / 2 video / 3 Audio / 4 documento / 5 localizacao
binario - base64 arquivo
nome_arquivo - Nome do arquivo

Vaviaveis Atendimento

atendente_username - Usuario Atendente
websocket - Referencia Socket
atendtoken - (sessão) token atendimento
atendid_<sessaoid> - (sessão) token do atendente
atendusu_<usuario> - (sessão) token do atendente
atendinfo_<token>  - Json com Token, SessaoID, Usuario
  
  Medlynx - Module
  
  Váriavel com as opções disponioveis
  %medlynx_opcoes%
  %medlynx_cenainicio%
  %medlynx_cenaespecialidade%
  %medlynx_cenadata%
  
  Pré Ação
 
  **Obtem as opções de unidades**
  ##MEDLYNXUNIDADES
  
  Valor
  %medlynx_unidade%
  
  **Obtem tipo de atendimento**
  
  ##MEDLYNXTPATENDIMENTO
  
  Valor
  %medlynx_tpatend%
  
  **Busca Plano**
  ##MEDLYNXBUSCAPLANO
  
  Valor
  %medlynx_buscaplano%
  
  **Listar Planos**
   ##MEDLYNXLISTARPLANOS
  
  Valor - contem jsom com os planos listados
  %medlynx_memplanos%
  
  Valor
   %medlynx_plano%
  
  **Listar Tipo de Especialidade**
  ##MEDLYNXTPESPECIALIDADE
  
  Valor - contem jsom com os planos listados
  %medlynx_memespecialidades%
  
  Valor - Informa que requer o submenu
  %medlynx_tpespecialidadesub%
  
  Valor
   %medlynx_tpespecialidade%
  
  
  **Busca Especialidade**
  ##MEDLYNXBUSCAESPECIALIDADE
  
  Valor
  %medlynx_buscaespecialidade%
  
  
  **Listar Especialidades**
   ##MEDLYNXLISTARESPECIALIDADE
  
   Valor - contem jsom com os planos listados
  %medlynx_memespecialidades%
  
  Valor
   %medlynx_especialidade%
  
**Listar Médicos**
   ##MEDLYNXLISTARMEDICOS
  
   Valor - contem jsom com os planos listados
  %medlynx_memmedicos%
  
  Valor
   %medlynx_medicos%
  
  **Listar Data**
   ##MEDLYNXLISTARDATA
  
  valor 
  %medlynx_memdata%
  
  Valor
   %medlynx_data%
  
  
 **Listar Hora**
   ##MEDLYNXLISTARHORA
  
valor 
  %medlynx_memagenda%
  
  Valor
   %medlynx_agenda%
  
**Confirma Agendamento**
   ##MEDLYNXCONFIRMA
  
  Requisitos
  %medlynx_cpf% - CPF
  %medlynx_nome% - Nome
  %medlynx_userlid% - User ID se cadastrado
  %medlynx_tel% - Telefone
  
Valor
   %medlynx_agendacod%
  
**Exibir info Agendamento**
   ##MEDLYNXEXIBIR

**Lista Agendamento**
   ##MEDLYNXLISTAAGENDA
  
  Valor
   %medlynx_agendacod%
  
**Deleta Agenda**
  ##MEDLYNXDELETAAGENDA
  
Valor
   %medlynx_agendacod%
  
