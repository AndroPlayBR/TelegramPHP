# 📱 Telegram Bot PHP Class - Documentação Completa

Uma classe PHP completa para interagir com a [API do Telegram Bot](https://core.telegram.org/bots/api).

**Autor Original:** Gabriele Grillo <gabry.grillo@alice.it>

---

## 📋 Índice

- [Instalação](#-instalação)
- [Configuração Inicial](#-configuração-inicial)
- [Constantes](#-constantes)
- [Métodos da API](#-métodos-da-api)
  - [Inicialização e Configuração](#inicialização-e-configuração)
  - [Envio de Mensagens](#envio-de-mensagens)
  - [Envio de Mídia](#envio-de-mídia)
  - [Gerenciamento de Chat](#gerenciamento-de-chat)
  - [Gerenciamento de Membros](#gerenciamento-de-membros)
  - [Teclados e Botões](#teclados-e-botões)
  - [Edição de Mensagens](#edição-de-mensagens)
  - [Stickers](#stickers)
  - [Pagamentos](#pagamentos)
  - [Jogos](#jogos)
  - [Métodos de Acesso a Dados](#métodos-de-acesso-a-dados)
  - [Webhook e Updates](#webhook-e-updates)

---

## 🚀 Instalação

Basta incluir o arquivo `Telegram.php` no seu projeto:

```php
<?php
require_once 'Telegram.php';
```

**Dependências opcionais:**
- `TelegramErrorLogger.php` - Para logging de erros (opcional)

---

## ⚙️ Configuração Inicial

### Construtor

```php
public function __construct($bot_token, $log_errors = true, array $proxy = [])
```

**Parâmetros:**
- `$bot_token` (string) - Token do bot obtido do [@BotFather](https://t.me/BotFather)
- `$log_errors` (bool) - Habilitar/desabilitar logging de erros (padrão: `true`)
- `$proxy` (array) - Configuração de proxy (opcional)

**Exemplo de uso básico:**

```php
<?php
require_once 'Telegram.php';

// Inicialização simples
$telegram = new Telegram('SEU_BOT_TOKEN_AQUI');

// Com proxy
$proxy = [
    'url' => 'proxy.example.com',
    'port' => 8080,
    'type' => CURLPROXY_HTTP,
    'auth' => 'usuario:senha'
];
$telegram = new Telegram('SEU_BOT_TOKEN_AQUI', true, $proxy);
```

---

## 📌 Constantes

A classe define constantes para identificar tipos de updates:

```php
Telegram::INLINE_QUERY      // Consulta inline
Telegram::CALLBACK_QUERY    // Callback de botão inline
Telegram::EDITED_MESSAGE    // Mensagem editada
Telegram::REPLY             // Resposta a mensagem
Telegram::MESSAGE           // Mensagem de texto
Telegram::PHOTO             // Foto
Telegram::VIDEO             // Vídeo
Telegram::AUDIO             // Áudio
Telegram::VOICE             // Mensagem de voz
Telegram::ANIMATION         // Animação/GIF
Telegram::STICKER           // Sticker
Telegram::DOCUMENT          // Documento
Telegram::LOCATION          // Localização
Telegram::CONTACT           // Contato
Telegram::CHANNEL_POST      // Post de canal
Telegram::NEW_CHAT_MEMBER   // Novo membro no chat
Telegram::LEFT_CHAT_MEMBER  // Membro saiu do chat
Telegram::MY_CHAT_MEMBER    // Atualização do status do bot no chat
```

---

## 📡 Métodos da API

### Inicialização e Configuração

---

#### `getMe()`
Retorna informações básicas sobre o bot.

```php
$bot_info = $telegram->getMe();

// Resposta exemplo:
// [
//     'ok' => true,
//     'result' => [
//         'id' => 123456789,
//         'is_bot' => true,
//         'first_name' => 'MeuBot',
//         'username' => 'meu_bot'
//     ]
// ]
```

---

#### `logOut()`
Desconecta da API do Telegram Cloud.

```php
$result = $telegram->logOut();
```

---

#### `close()`
Fecha a instância do bot.

```php
$result = $telegram->close();
```

---

#### `endpoint($api, array $content, $post = true)`
Método genérico para chamar qualquer endpoint da API.

```php
// Exemplo: Chamar qualquer método da API
$result = $telegram->endpoint('sendMessage', [
    'chat_id' => 123456789,
    'text' => 'Olá!'
]);
```

---

#### `respondSuccess()`
Retorna HTTP 200 para o Telegram (webhook).

```php
echo $telegram->respondSuccess();
// Retorna: {"status":"success"}
```

---

### Envio de Mensagens

---

#### `sendMessage(array $content)`
Envia uma mensagem de texto.

```php
// Mensagem simples
$telegram->sendMessage([
    'chat_id' => 123456789,
    'text' => 'Olá, mundo!'
]);

// Com formatação Markdown
$telegram->sendMessage([
    'chat_id' => 123456789,
    'text' => '*Negrito* _Itálico_ `Código`',
    'parse_mode' => 'Markdown'
]);

// Com formatação HTML
$telegram->sendMessage([
    'chat_id' => 123456789,
    'text' => '<b>Negrito</b> <i>Itálico</i> <code>Código</code>',
    'parse_mode' => 'HTML'
]);

// Desabilitar preview de link
$telegram->sendMessage([
    'chat_id' => 123456789,
    'text' => 'Confira: https://example.com',
    'disable_web_page_preview' => true
]);

// Responder a uma mensagem
$telegram->sendMessage([
    'chat_id' => 123456789,
    'text' => 'Esta é uma resposta!',
    'reply_to_message_id' => 987654321
]);
```

---

#### `copyMessage(array $content)`
Copia uma mensagem de um chat para outro.

```php
$telegram->copyMessage([
    'chat_id' => 123456789,        // Chat destino
    'from_chat_id' => 987654321,   // Chat origem
    'message_id' => 100            // ID da mensagem
]);
```

---

#### `forwardMessage(array $content)`
Encaminha uma mensagem.

```php
$telegram->forwardMessage([
    'chat_id' => 123456789,        // Chat destino
    'from_chat_id' => 987654321,   // Chat origem
    'message_id' => 100            // ID da mensagem
]);
```

---

### Envio de Mídia

---

#### `sendPhoto(array $content)`
Envia uma foto.

```php
// Por URL
$telegram->sendPhoto([
    'chat_id' => 123456789,
    'photo' => 'https://example.com/foto.jpg',
    'caption' => 'Minha foto!'
]);

// Por file_id (foto já enviada anteriormente)
$telegram->sendPhoto([
    'chat_id' => 123456789,
    'photo' => 'AgACAgIAAxkBAAI...'
]);

// Upload de arquivo local
$telegram->sendPhoto([
    'chat_id' => 123456789,
    'photo' => curl_file_create('/caminho/para/foto.jpg'),
    'caption' => 'Foto do meu computador'
]);
```

---

#### `sendAudio(array $content)`
Envia um arquivo de áudio.

```php
$telegram->sendAudio([
    'chat_id' => 123456789,
    'audio' => 'https://example.com/musica.mp3',
    'caption' => 'Minha música favorita',
    'title' => 'Nome da Música',
    'performer' => 'Artista'
]);
```

---

#### `sendDocument(array $content)`
Envia um documento.

```php
$telegram->sendDocument([
    'chat_id' => 123456789,
    'document' => curl_file_create('/caminho/arquivo.pdf'),
    'caption' => 'Documento importante'
]);
```

---

#### `sendVideo(array $content)`
Envia um vídeo.

```php
$telegram->sendVideo([
    'chat_id' => 123456789,
    'video' => 'https://example.com/video.mp4',
    'caption' => 'Meu vídeo',
    'width' => 1920,
    'height' => 1080,
    'duration' => 120
]);
```

---

#### `sendAnimation(array $content)`
Envia uma animação (GIF).

```php
$telegram->sendAnimation([
    'chat_id' => 123456789,
    'animation' => 'https://example.com/animacao.gif',
    'caption' => 'GIF engraçado!'
]);
```

---

#### `sendVoice(array $content)`
Envia uma mensagem de voz.

```php
$telegram->sendVoice([
    'chat_id' => 123456789,
    'voice' => curl_file_create('/caminho/audio.ogg'),
    'caption' => 'Mensagem de voz'
]);
```

---

#### `sendVideoNote(array $content)`
Envia uma nota de vídeo (vídeo circular).

```php
$telegram->sendVideoNote([
    'chat_id' => 123456789,
    'video_note' => curl_file_create('/caminho/video_note.mp4'),
    'duration' => 30,
    'length' => 240
]);
```

---

#### `sendSticker(array $content)`
Envia um sticker.

```php
$telegram->sendSticker([
    'chat_id' => 123456789,
    'sticker' => 'CAACAgIAAxkBAAI...' // file_id do sticker
]);
```

---

#### `sendMediaGroup(array $content)`
Envia um grupo de fotos ou vídeos como álbum.

```php
$telegram->sendMediaGroup([
    'chat_id' => 123456789,
    'media' => json_encode([
        [
            'type' => 'photo',
            'media' => 'https://example.com/foto1.jpg',
            'caption' => 'Foto 1'
        ],
        [
            'type' => 'photo',
            'media' => 'https://example.com/foto2.jpg'
        ],
        [
            'type' => 'video',
            'media' => 'https://example.com/video.mp4'
        ]
    ])
]);
```

---

#### `sendLocation(array $content)`
Envia uma localização.

```php
// Localização estática
$telegram->sendLocation([
    'chat_id' => 123456789,
    'latitude' => -23.5505,
    'longitude' => -46.6333
]);

// Localização ao vivo
$telegram->sendLocation([
    'chat_id' => 123456789,
    'latitude' => -23.5505,
    'longitude' => -46.6333,
    'live_period' => 3600 // Duração em segundos (máx 86400)
]);
```

---

#### `editMessageLiveLocation(array $content)`
Atualiza uma localização ao vivo.

```php
$telegram->editMessageLiveLocation([
    'chat_id' => 123456789,
    'message_id' => 100,
    'latitude' => -23.5510,
    'longitude' => -46.6340
]);
```

---

#### `stopMessageLiveLocation(array $content)`
Para uma localização ao vivo.

```php
$telegram->stopMessageLiveLocation([
    'chat_id' => 123456789,
    'message_id' => 100
]);
```

---

#### `sendVenue(array $content)`
Envia informações sobre um local.

```php
$telegram->sendVenue([
    'chat_id' => 123456789,
    'latitude' => -23.5505,
    'longitude' => -46.6333,
    'title' => 'Restaurante Legal',
    'address' => 'Rua Exemplo, 123 - São Paulo'
]);
```

---

#### `sendContact(array $content)`
Envia um contato.

```php
$telegram->sendContact([
    'chat_id' => 123456789,
    'phone_number' => '+5511999999999',
    'first_name' => 'João',
    'last_name' => 'Silva'
]);
```

---

#### `sendPoll(array $content)`
Envia uma enquete.

```php
// Enquete regular
$telegram->sendPoll([
    'chat_id' => 123456789,
    'question' => 'Qual sua cor favorita?',
    'options' => json_encode(['Azul', 'Vermelho', 'Verde', 'Amarelo']),
    'is_anonymous' => false
]);

// Quiz
$telegram->sendPoll([
    'chat_id' => 123456789,
    'question' => 'Qual a capital do Brasil?',
    'options' => json_encode(['São Paulo', 'Rio de Janeiro', 'Brasília', 'Salvador']),
    'type' => 'quiz',
    'correct_option_id' => 2,
    'explanation' => 'Brasília é a capital federal desde 1960!'
]);
```

---

#### `sendDice(array $content)`
Envia um dado animado.

```php
// Dado normal 🎲
$telegram->sendDice([
    'chat_id' => 123456789,
    'emoji' => '🎲'
]);

// Dardo 🎯
$telegram->sendDice([
    'chat_id' => 123456789,
    'emoji' => '🎯'
]);

// Basquete 🏀
$telegram->sendDice([
    'chat_id' => 123456789,
    'emoji' => '🏀'
]);

// Futebol ⚽
$telegram->sendDice([
    'chat_id' => 123456789,
    'emoji' => '⚽'
]);

// Caça-níqueis 🎰
$telegram->sendDice([
    'chat_id' => 123456789,
    'emoji' => '🎰'
]);

// Boliche 🎳
$telegram->sendDice([
    'chat_id' => 123456789,
    'emoji' => '🎳'
]);
```

---

#### `sendChatAction(array $content)`
Mostra uma ação de digitação ou upload.

```php
// Digitando...
$telegram->sendChatAction([
    'chat_id' => 123456789,
    'action' => 'typing'
]);

// Enviando foto...
$telegram->sendChatAction([
    'chat_id' => 123456789,
    'action' => 'upload_photo'
]);

// Ações disponíveis:
// typing, upload_photo, record_video, upload_video,
// record_voice, upload_voice, upload_document,
// find_location, record_video_note, upload_video_note
```

---

### Gerenciamento de Chat

---

#### `getChat(array $content)`
Obtém informações sobre um chat.

```php
$chat = $telegram->getChat([
    'chat_id' => 123456789
]);

// Retorna informações como: título, descrição, foto, etc.
```

---

#### `getChatAdministrators(array $content)`
Lista os administradores de um chat.

```php
$admins = $telegram->getChatAdministrators([
    'chat_id' => -1001234567890
]);

foreach ($admins['result'] as $admin) {
    echo $admin['user']['first_name'] . ' - ' . $admin['status'] . "\n";
}
```

---

#### `getChatMemberCount(array $content)`
Conta os membros de um chat.

```php
$count = $telegram->getChatMemberCount([
    'chat_id' => -1001234567890
]);

echo "Total de membros: " . $count['result'];
```

---

#### `getChatMember(array $content)`
Obtém informações sobre um membro específico.

```php
$member = $telegram->getChatMember([
    'chat_id' => -1001234567890,
    'user_id' => 123456789
]);

// Retorna: status (creator, administrator, member, restricted, left, kicked)
echo "Status: " . $member['result']['status'];
```

---

#### `leaveChat(array $content)`
Faz o bot sair de um chat.

```php
$telegram->leaveChat([
    'chat_id' => -1001234567890
]);
```

---

#### `setChatTitle(array $content)`
Define o título do chat.

```php
$telegram->setChatTitle([
    'chat_id' => -1001234567890,
    'title' => 'Novo Título do Grupo'
]);
```

---

#### `setChatDescription(array $content)`
Define a descrição do chat.

```php
$telegram->setChatDescription([
    'chat_id' => -1001234567890,
    'description' => 'Esta é a descrição do grupo.'
]);
```

---

#### `setChatPhoto(array $content)`
Define a foto do chat.

```php
$telegram->setChatPhoto([
    'chat_id' => -1001234567890,
    'photo' => curl_file_create('/caminho/foto.jpg')
]);
```

---

#### `deleteChatPhoto(array $content)`
Remove a foto do chat.

```php
$telegram->deleteChatPhoto([
    'chat_id' => -1001234567890
]);
```

---

#### `pinChatMessage(array $content)`
Fixa uma mensagem no chat.

```php
$telegram->pinChatMessage([
    'chat_id' => -1001234567890,
    'message_id' => 100,
    'disable_notification' => true
]);
```

---

#### `unpinChatMessage(array $content)`
Desfixa uma mensagem.

```php
$telegram->unpinChatMessage([
    'chat_id' => -1001234567890,
    'message_id' => 100
]);
```

---

#### `unpinAllChatMessages(array $content)`
Desfixa todas as mensagens.

```php
$telegram->unpinAllChatMessages([
    'chat_id' => -1001234567890
]);
```

---

#### `setChatPermissions(array $content)`
Define as permissões padrão do chat.

```php
$telegram->setChatPermissions([
    'chat_id' => -1001234567890,
    'permissions' => json_encode([
        'can_send_messages' => true,
        'can_send_media_messages' => true,
        'can_send_polls' => false,
        'can_send_other_messages' => true,
        'can_add_web_page_previews' => true,
        'can_change_info' => false,
        'can_invite_users' => true,
        'can_pin_messages' => false
    ])
]);
```

---

### Gerenciamento de Membros

---

#### `banChatMember(array $content)`
Bane um usuário do chat.

```php
$telegram->banChatMember([
    'chat_id' => -1001234567890,
    'user_id' => 123456789,
    'until_date' => time() + 86400, // Ban por 24 horas
    'revoke_messages' => true       // Deleta mensagens do usuário
]);
```

---

#### `unbanChatMember(array $content)`
Remove o ban de um usuário.

```php
$telegram->unbanChatMember([
    'chat_id' => -1001234567890,
    'user_id' => 123456789,
    'only_if_banned' => true
]);
```

---

#### `restrictChatMember(array $content)`
Restringe as permissões de um usuário.

```php
$telegram->restrictChatMember([
    'chat_id' => -1001234567890,
    'user_id' => 123456789,
    'permissions' => json_encode([
        'can_send_messages' => true,
        'can_send_media_messages' => false,
        'can_send_polls' => false,
        'can_send_other_messages' => false
    ]),
    'until_date' => time() + 3600 // Por 1 hora
]);
```

---

#### `promoteChatMember(array $content)`
Promove um usuário a administrador.

```php
$telegram->promoteChatMember([
    'chat_id' => -1001234567890,
    'user_id' => 123456789,
    'can_change_info' => false,
    'can_post_messages' => true,
    'can_edit_messages' => true,
    'can_delete_messages' => true,
    'can_invite_users' => true,
    'can_restrict_members' => true,
    'can_pin_messages' => true,
    'can_promote_members' => false
]);
```

---

#### `setChatAdministratorCustomTitle(array $content)`
Define um título personalizado para um administrador.

```php
$telegram->setChatAdministratorCustomTitle([
    'chat_id' => -1001234567890,
    'user_id' => 123456789,
    'custom_title' => 'Moderador Chefe'
]);
```

---

#### `banChatSenderChat(array $content)`
Bane um canal de um supergrupo ou canal.

```php
$telegram->banChatSenderChat([
    'chat_id' => -1001234567890,
    'sender_chat_id' => -1009876543210
]);
```

---

#### `unbanChatSenderChat(array $content)`
Remove o ban de um canal.

```php
$telegram->unbanChatSenderChat([
    'chat_id' => -1001234567890,
    'sender_chat_id' => -1009876543210
]);
```

---

### Links de Convite

---

#### `exportChatInviteLink(array $content)`
Gera um novo link de convite principal.

```php
$link = $telegram->exportChatInviteLink([
    'chat_id' => -1001234567890
]);

echo "Link de convite: " . $link['result'];
```

---

#### `createChatInviteLink(array $content)`
Cria um link de convite adicional.

```php
$link = $telegram->createChatInviteLink([
    'chat_id' => -1001234567890,
    'name' => 'Link Promocional',
    'expire_date' => time() + 86400 * 7, // Expira em 7 dias
    'member_limit' => 100,                // Máximo 100 usos
    'creates_join_request' => false
]);

echo "Link: " . $link['result']['invite_link'];
```

---

#### `editChatInviteLink(array $content)`
Edita um link de convite.

```php
$telegram->editChatInviteLink([
    'chat_id' => -1001234567890,
    'invite_link' => 'https://t.me/+abc123',
    'name' => 'Novo Nome',
    'member_limit' => 50
]);
```

---

#### `revokeChatInviteLink(array $content)`
Revoga um link de convite.

```php
$telegram->revokeChatInviteLink([
    'chat_id' => -1001234567890,
    'invite_link' => 'https://t.me/+abc123'
]);
```

---

#### `approveChatJoinRequest(array $content)`
Aprova uma solicitação de entrada.

```php
$telegram->approveChatJoinRequest([
    'chat_id' => -1001234567890,
    'user_id' => 123456789
]);
```

---

#### `declineChatJoinRequest(array $content)`
Recusa uma solicitação de entrada.

```php
$telegram->declineChatJoinRequest([
    'chat_id' => -1001234567890,
    'user_id' => 123456789
]);
```

---

### Teclados e Botões

---

#### `buildKeyBoard(array $options, $onetime, $resize, $selective)`
Cria um teclado de resposta personalizado.

```php
// Teclado simples
$keyboard = $telegram->buildKeyBoard([
    ['Opção 1', 'Opção 2'],
    ['Opção 3', 'Opção 4']
], true, true, true);

$telegram->sendMessage([
    'chat_id' => 123456789,
    'text' => 'Escolha uma opção:',
    'reply_markup' => $keyboard
]);
```

---

#### `buildKeyboardButton($text, $request_contact, $request_location)`
Cria um botão de teclado.

```php
// Botão para solicitar contato
$button_contact = $telegram->buildKeyboardButton('📱 Enviar Contato', true, false);

// Botão para solicitar localização
$button_location = $telegram->buildKeyboardButton('📍 Enviar Localização', false, true);

$keyboard = $telegram->buildKeyBoard([
    [$button_contact],
    [$button_location]
], true, true, false);

$telegram->sendMessage([
    'chat_id' => 123456789,
    'text' => 'Compartilhe suas informações:',
    'reply_markup' => $keyboard
]);
```

---

#### `buildInlineKeyBoard(array $options)`
Cria um teclado inline.

```php
$keyboard = $telegram->buildInlineKeyBoard([
    [
        $telegram->buildInlineKeyboardButton('🔗 Site', 'https://example.com'),
        $telegram->buildInlineKeyboardButton('📞 Suporte', 'https://t.me/suporte')
    ],
    [
        $telegram->buildInlineKeyboardButton('✅ Confirmar', '', 'confirm_action'),
        $telegram->buildInlineKeyboardButton('❌ Cancelar', '', 'cancel_action')
    ]
]);

$telegram->sendMessage([
    'chat_id' => 123456789,
    'text' => 'Escolha uma opção:',
    'reply_markup' => $keyboard
]);
```

---

#### `buildInlineKeyboardButton($text, $url, $callback_data, ...)`
Cria um botão inline individual.

```php
// Botão com URL
$button_url = $telegram->buildInlineKeyboardButton(
    'Visitar Site',     // Texto
    'https://site.com'  // URL
);

// Botão com callback
$button_callback = $telegram->buildInlineKeyboardButton(
    'Clique Aqui',      // Texto
    '',                 // URL (vazio)
    'meu_callback_data' // Callback data
);

// Botão para switch inline query
$button_inline = $telegram->buildInlineKeyboardButton(
    'Pesquisar',        // Texto
    '',                 // URL
    '',                 // Callback
    'termo de busca'    // Switch inline query
);

// Botão para switch inline query no chat atual
$button_inline_current = $telegram->buildInlineKeyboardButton(
    'Pesquisar Aqui',   // Texto
    '',                 // URL
    '',                 // Callback
    null,               // Switch inline query
    'termo de busca'    // Switch inline query current chat
);

// Botão Pay
$button_pay = $telegram->buildInlineKeyboardButton(
    '💳 Pagar',
    '', '', null, null, '', true
);
```

---

#### `buildKeyBoardHide($selective)`
Oculta o teclado personalizado.

```php
$hide = $telegram->buildKeyBoardHide(true);

$telegram->sendMessage([
    'chat_id' => 123456789,
    'text' => 'Teclado removido!',
    'reply_markup' => $hide
]);
```

---

#### `buildForceReply($selective)`
Força o usuário a responder.

```php
$force_reply = $telegram->buildForceReply(true);

$telegram->sendMessage([
    'chat_id' => 123456789,
    'text' => 'Por favor, responda esta mensagem:',
    'reply_markup' => $force_reply
]);
```

---

### Edição de Mensagens

---

#### `editMessageText(array $content)`
Edita o texto de uma mensagem.

```php
$telegram->editMessageText([
    'chat_id' => 123456789,
    'message_id' => 100,
    'text' => 'Texto atualizado!',
    'parse_mode' => 'HTML'
]);
```

---

#### `editMessageCaption(array $content)`
Edita a legenda de uma mídia.

```php
$telegram->editMessageCaption([
    'chat_id' => 123456789,
    'message_id' => 100,
    'caption' => 'Nova legenda!',
    'parse_mode' => 'HTML'
]);
```

---

#### `editMessageMedia(array $content)`
Edita a mídia de uma mensagem.

```php
$telegram->editMessageMedia([
    'chat_id' => 123456789,
    'message_id' => 100,
    'media' => json_encode([
        'type' => 'photo',
        'media' => 'https://example.com/nova_foto.jpg',
        'caption' => 'Nova foto!'
    ])
]);
```

---

#### `editMessageReplyMarkup(array $content)`
Edita os botões inline de uma mensagem.

```php
$new_keyboard = $telegram->buildInlineKeyBoard([
    [$telegram->buildInlineKeyboardButton('Novo Botão', '', 'new_callback')]
]);

$telegram->editMessageReplyMarkup([
    'chat_id' => 123456789,
    'message_id' => 100,
    'reply_markup' => $new_keyboard
]);
```

---

#### `deleteMessage(array $content)`
Deleta uma mensagem.

```php
$telegram->deleteMessage([
    'chat_id' => 123456789,
    'message_id' => 100
]);
```

---

#### `stopPoll(array $content)`
Encerra uma enquete.

```php
$telegram->stopPoll([
    'chat_id' => 123456789,
    'message_id' => 100
]);
```

---

### Callbacks e Inline

---

#### `answerCallbackQuery(array $content)`
Responde a um callback de botão inline.

```php
// Resposta simples (fecha o loading)
$telegram->answerCallbackQuery([
    'callback_query_id' => $telegram->Callback_ID()
]);

// Com notificação
$telegram->answerCallbackQuery([
    'callback_query_id' => $telegram->Callback_ID(),
    'text' => 'Ação realizada com sucesso!'
]);

// Com alerta
$telegram->answerCallbackQuery([
    'callback_query_id' => $telegram->Callback_ID(),
    'text' => '⚠️ Atenção: Esta ação não pode ser desfeita!',
    'show_alert' => true
]);

// Com URL
$telegram->answerCallbackQuery([
    'callback_query_id' => $telegram->Callback_ID(),
    'url' => 'https://t.me/your_bot?start=xyz'
]);
```

---

#### `answerInlineQuery(array $content)`
Responde a uma inline query.

```php
$results = json_encode([
    [
        'type' => 'article',
        'id' => '1',
        'title' => 'Resultado 1',
        'description' => 'Descrição do resultado 1',
        'input_message_content' => [
            'message_text' => 'Você selecionou o Resultado 1!'
        ]
    ],
    [
        'type' => 'article',
        'id' => '2',
        'title' => 'Resultado 2',
        'description' => 'Descrição do resultado 2',
        'input_message_content' => [
            'message_text' => 'Você selecionou o Resultado 2!'
        ]
    ]
]);

$telegram->answerInlineQuery([
    'inline_query_id' => $telegram->data['inline_query']['id'],
    'results' => $results,
    'cache_time' => 300
]);
```

---

### Comandos do Bot

---

#### `setMyCommands(array $content)`
Define a lista de comandos do bot.

```php
$telegram->setMyCommands([
    'commands' => json_encode([
        ['command' => 'start', 'description' => 'Iniciar o bot'],
        ['command' => 'help', 'description' => 'Mostrar ajuda'],
        ['command' => 'settings', 'description' => 'Configurações'],
        ['command' => 'about', 'description' => 'Sobre o bot']
    ])
]);

// Comandos para administradores apenas
$telegram->setMyCommands([
    'commands' => json_encode([
        ['command' => 'ban', 'description' => 'Banir usuário'],
        ['command' => 'unban', 'description' => 'Desbanir usuário'],
        ['command' => 'mute', 'description' => 'Silenciar usuário']
    ]),
    'scope' => json_encode([
        'type' => 'chat_administrators'
    ])
]);
```

---

#### `getMyCommands(array $content)`
Obtém a lista de comandos.

```php
$commands = $telegram->getMyCommands([]);
```

---

#### `deleteMyCommands(array $content)`
Remove os comandos do bot.

```php
$telegram->deleteMyCommands([]);
```

---

#### `setChatMenuButton(array $content)`
Define o botão do menu do chat.

```php
// Menu padrão
$telegram->setChatMenuButton([
    'menu_button' => json_encode([
        'type' => 'default'
    ])
]);

// Web App
$telegram->setChatMenuButton([
    'menu_button' => json_encode([
        'type' => 'web_app',
        'text' => 'Abrir App',
        'web_app' => [
            'url' => 'https://example.com/webapp'
        ]
    ])
]);
```

---

#### `getChatMenuButton(array $content)`
Obtém o botão do menu atual.

```php
$menu = $telegram->getChatMenuButton([
    'chat_id' => 123456789
]);
```

---

#### `setMyDefaultAdministratorRights(array $content)`
Define os direitos padrão do bot como administrador.

```php
$telegram->setMyDefaultAdministratorRights([
    'rights' => json_encode([
        'can_manage_chat' => true,
        'can_delete_messages' => true,
        'can_restrict_members' => true
    ])
]);
```

---

#### `getMyDefaultAdministratorRights(array $content)`
Obtém os direitos padrão do bot.

```php
$rights = $telegram->getMyDefaultAdministratorRights([]);
```

---

### Stickers

---

#### `getStickerSet(array $content)`
Obtém um conjunto de stickers.

```php
$sticker_set = $telegram->getStickerSet([
    'name' => 'Animals'
]);
```

---

#### `uploadStickerFile(array $content)`
Faz upload de um arquivo para criar sticker.

```php
$telegram->uploadStickerFile([
    'user_id' => 123456789,
    'png_sticker' => curl_file_create('/caminho/sticker.png')
]);
```

---

#### `createNewStickerSet(array $content)`
Cria um novo conjunto de stickers.

```php
$telegram->createNewStickerSet([
    'user_id' => 123456789,
    'name' => 'stickers_by_meubot',
    'title' => 'Meus Stickers',
    'png_sticker' => curl_file_create('/caminho/sticker.png'),
    'emojis' => '😀'
]);
```

---

#### `addStickerToSet(array $content)`
Adiciona um sticker a um conjunto.

```php
$telegram->addStickerToSet([
    'user_id' => 123456789,
    'name' => 'stickers_by_meubot',
    'png_sticker' => curl_file_create('/caminho/sticker2.png'),
    'emojis' => '😎'
]);
```

---

#### `setStickerPositionInSet(array $content)`
Define a posição de um sticker no conjunto.

```php
$telegram->setStickerPositionInSet([
    'sticker' => 'CAACAgIAAxkBAAI...',
    'position' => 0
]);
```

---

#### `deleteStickerFromSet(array $content)`
Remove um sticker do conjunto.

```php
$telegram->deleteStickerFromSet([
    'sticker' => 'CAACAgIAAxkBAAI...'
]);
```

---

#### `setStickerSetThumb(array $content)`
Define a miniatura do conjunto de stickers.

```php
$telegram->setStickerSetThumb([
    'name' => 'stickers_by_meubot',
    'user_id' => 123456789,
    'thumb' => curl_file_create('/caminho/thumb.png')
]);
```

---

#### `setChatStickerSet(array $content)`
Define o conjunto de stickers de um grupo.

```php
$telegram->setChatStickerSet([
    'chat_id' => -1001234567890,
    'sticker_set_name' => 'Animals'
]);
```

---

#### `deleteChatStickerSet(array $content)`
Remove o conjunto de stickers de um grupo.

```php
$telegram->deleteChatStickerSet([
    'chat_id' => -1001234567890
]);
```

---

### Pagamentos

---

#### `sendInvoice(array $content)`
Envia uma fatura para pagamento.

```php
$telegram->sendInvoice([
    'chat_id' => 123456789,
    'title' => 'Produto Premium',
    'description' => 'Acesso vitalício ao produto',
    'payload' => 'premium_123',
    'provider_token' => 'SEU_PROVIDER_TOKEN',
    'currency' => 'BRL',
    'prices' => json_encode([
        ['label' => 'Produto', 'amount' => 9990], // R$ 99,90
        ['label' => 'Desconto', 'amount' => -1000] // -R$ 10,00
    ]),
    'start_parameter' => 'buy_premium',
    'need_name' => true,
    'need_email' => true
]);
```

---

#### `answerShippingQuery(array $content)`
Responde a consulta de envio.

```php
$telegram->answerShippingQuery([
    'shipping_query_id' => 'query_id_aqui',
    'ok' => true,
    'shipping_options' => json_encode([
        [
            'id' => 'express',
            'title' => 'Envio Expresso',
            'prices' => [
                ['label' => 'Frete Expresso', 'amount' => 1500]
            ]
        ],
        [
            'id' => 'normal',
            'title' => 'Envio Normal',
            'prices' => [
                ['label' => 'Frete Normal', 'amount' => 500]
            ]
        ]
    ])
]);
```

---

#### `answerPreCheckoutQuery(array $content)`
Responde a consulta de pré-checkout.

```php
// Aprovar pagamento
$telegram->answerPreCheckoutQuery([
    'pre_checkout_query_id' => 'query_id_aqui',
    'ok' => true
]);

// Rejeitar pagamento
$telegram->answerPreCheckoutQuery([
    'pre_checkout_query_id' => 'query_id_aqui',
    'ok' => false,
    'error_message' => 'Produto indisponível no momento'
]);
```

---

### Jogos

---

#### `sendGame(array $content)`
Envia um jogo.

```php
$telegram->sendGame([
    'chat_id' => 123456789,
    'game_short_name' => 'meu_jogo'
]);
```

---

#### `setGameScore(array $content)`
Define a pontuação de um jogo.

```php
$telegram->setGameScore([
    'user_id' => 123456789,
    'score' => 1000,
    'chat_id' => 123456789,
    'message_id' => 100,
    'force' => false,
    'disable_edit_message' => false
]);
```

---

#### `getGameHighScores(array $content)`
Obtém o ranking do jogo.

```php
$scores = $telegram->getGameHighScores([
    'user_id' => 123456789,
    'chat_id' => 123456789,
    'message_id' => 100
]);
```

---

### Passport

---

#### `setPassportDataErrors(array $content)`
Define erros em dados do Telegram Passport.

```php
$telegram->setPassportDataErrors([
    'user_id' => 123456789,
    'errors' => json_encode([
        [
            'source' => 'data',
            'type' => 'personal_details',
            'field_name' => 'first_name',
            'data_hash' => 'abc123',
            'message' => 'Nome incorreto'
        ]
    ])
]);
```

---

### Métodos de Acesso a Dados

Estes métodos permitem acessar informações do update atual recebido pelo bot.

---

#### `getData()`
Obtém os dados brutos do update.

```php
$data = $telegram->getData();
print_r($data);
```

---

#### `setData(array $data)`
Define os dados manualmente.

```php
$telegram->setData($custom_data);
```

---

#### `getUpdateType()`
Identifica o tipo de update recebido.

```php
$type = $telegram->getUpdateType();

switch ($type) {
    case Telegram::MESSAGE:
        echo "Mensagem de texto recebida";
        break;
    case Telegram::CALLBACK_QUERY:
        echo "Callback recebido";
        break;
    case Telegram::PHOTO:
        echo "Foto recebida";
        break;
    // ... outros tipos
}
```

---

#### `Text()`
Obtém o texto da mensagem ou callback data.

```php
$text = $telegram->Text();
echo "Usuário disse: " . $text;
```

---

#### `Caption()`
Obtém a legenda de uma mídia.

```php
$caption = $telegram->Caption();
```

---

#### `ChatID()`
Obtém o ID do chat atual.

```php
$chat_id = $telegram->ChatID();
```

---

#### `Chat()`
Obtém informações completas do chat.

```php
$chat = $telegram->Chat();
echo "Tipo de chat: " . $chat['type'];
echo "Título: " . $chat['title'];
```

---

#### `MessageID()`
Obtém o ID da mensagem.

```php
$message_id = $telegram->MessageID();
```

---

#### `ReplyToMessageID()`
Obtém o ID da mensagem respondida.

```php
$reply_id = $telegram->ReplyToMessageID();
```

---

#### `ReplyToMessageFromUserID()`
Obtém o ID do usuário original de uma mensagem encaminhada.

```php
$original_user_id = $telegram->ReplyToMessageFromUserID();
```

---

#### `UserID()`
Obtém o ID do usuário que enviou a mensagem.

```php
$user_id = $telegram->UserID();
```

---

#### `FirstName()`
Obtém o primeiro nome do usuário.

```php
$first_name = $telegram->FirstName();
```

---

#### `LastName()`
Obtém o sobrenome do usuário.

```php
$last_name = $telegram->LastName();
```

---

#### `Username()`
Obtém o username do usuário.

```php
$username = $telegram->Username();
echo "Username: @" . $username;
```

---

#### `Date()`
Obtém a data/hora da mensagem (timestamp Unix).

```php
$date = $telegram->Date();
echo "Data: " . date('d/m/Y H:i:s', $date);
```

---

#### `Location()`
Obtém a localização enviada.

```php
$location = $telegram->Location();
echo "Latitude: " . $location['latitude'];
echo "Longitude: " . $location['longitude'];
```

---

#### `UpdateID()`
Obtém o ID do update.

```php
$update_id = $telegram->UpdateID();
```

---

#### `UpdateCount()`
Conta o número de updates pendentes.

```php
$count = $telegram->UpdateCount();
```

---

#### `FromID()`
Obtém o ID do usuário original de mensagem encaminhada.

```php
$from_id = $telegram->FromID();
```

---

#### `FromChatID()`
Obtém o ID do chat de origem de mensagem encaminhada.

```php
$from_chat_id = $telegram->FromChatID();
```

---

#### `messageFromGroup()`
Verifica se a mensagem é de um grupo.

```php
if ($telegram->messageFromGroup()) {
    echo "Mensagem de grupo";
} else {
    echo "Mensagem privada";
}
```

---

#### `messageFromGroupTitle()`
Obtém o título do grupo.

```php
$group_title = $telegram->messageFromGroupTitle();
```

---

#### `getContactPhoneNumber()`
Obtém o número de telefone do contato enviado.

```php
$phone = $telegram->getContactPhoneNumber();
```

---

### Callback Query Helpers

---

#### `Callback_Query()`
Obtém os dados completos do callback.

```php
$callback = $telegram->Callback_Query();
```

---

#### `Callback_ID()`
Obtém o ID do callback (para responder).

```php
$callback_id = $telegram->Callback_ID();
```

---

#### `Callback_Data()`
Obtém os dados do callback.

```php
$callback_data = $telegram->Callback_Data();

// Exemplo de tratamento:
if ($callback_data == 'confirm') {
    // Ação de confirmação
} elseif ($callback_data == 'cancel') {
    // Ação de cancelamento
}
```

---

#### `Callback_Message()`
Obtém a mensagem associada ao callback.

```php
$message = $telegram->Callback_Message();
```

---

#### `Callback_ChatID()`
Obtém o chat ID do callback (deprecated, use ChatID()).

```php
$chat_id = $telegram->Callback_ChatID();
```

---

#### `Callback_FromID()`
Obtém o ID do usuário que clicou no botão.

```php
$from_id = $telegram->Callback_FromID();
```

---

#### `Inline_Query()`
Obtém os dados da inline query.

```php
$inline = $telegram->Inline_Query();
$query = $inline['query'];
```

---

### Webhook e Updates

---

#### `setWebhook($url, $certificate = '')`
Configura o webhook do bot.

```php
// Sem certificado (usando HTTPS válido)
$telegram->setWebhook('https://meusite.com/bot.php');

// Com certificado auto-assinado
$telegram->setWebhook(
    'https://meusite.com/bot.php',
    '/caminho/para/certificado.pem'
);
```

---

#### `deleteWebhook()`
Remove o webhook.

```php
$telegram->deleteWebhook();
```

---

#### `getUpdates($offset, $limit, $timeout, $update)`
Obtém updates usando long polling.

```php
// Uso básico
$updates = $telegram->getUpdates();

// Com parâmetros
$updates = $telegram->getUpdates(
    0,      // offset
    100,    // limite
    30,     // timeout em segundos
    true    // atualizar automaticamente
);

// Loop de polling
while (true) {
    $updates = $telegram->getUpdates();
    
    if (isset($updates['result'])) {
        foreach ($updates['result'] as $update) {
            $telegram->setData($update);
            // Processar cada update
            echo "Mensagem: " . $telegram->Text() . "\n";
        }
    }
    
    sleep(1);
}
```

---

#### `serveUpdate($update)`
Processa um update específico da lista.

```php
$updates = $telegram->getUpdates();

for ($i = 0; $i < $telegram->UpdateCount(); $i++) {
    $telegram->serveUpdate($i);
    
    $text = $telegram->Text();
    $chat_id = $telegram->ChatID();
    
    // Processar...
}
```

---

### Arquivos

---

#### `getFile($file_id)`
Obtém informações sobre um arquivo para download.

```php
$file = $telegram->getFile('BQACAgIAAxk...');

// Resultado:
// [
//     'ok' => true,
//     'result' => [
//         'file_id' => 'BQACAgIAAxk...',
//         'file_unique_id' => 'AgADAgAT...',
//         'file_size' => 12345,
//         'file_path' => 'documents/file_0.pdf'
//     ]
// ]
```

---

#### `downloadFile($telegram_file_path, $local_file_path)`
Faz download de um arquivo do Telegram.

```php
// Primeiro obtenha o file_path
$file = $telegram->getFile('BQACAgIAAxk...');
$file_path = $file['result']['file_path'];

// Depois faça o download
$telegram->downloadFile($file_path, '/caminho/local/arquivo.pdf');
```

---

#### `getUserProfilePhotos(array $content)`
Obtém as fotos de perfil de um usuário.

```php
$photos = $telegram->getUserProfilePhotos([
    'user_id' => 123456789,
    'limit' => 5
]);

foreach ($photos['result']['photos'] as $photo_sizes) {
    // Cada foto vem em diferentes tamanhos
    $largest = end($photo_sizes);
    echo "File ID: " . $largest['file_id'] . "\n";
}
```

---

## 📝 Exemplo Completo de Bot

```php
<?php
require_once 'Telegram.php';

$bot_token = 'SEU_BOT_TOKEN_AQUI';
$telegram = new Telegram($bot_token);

// Obtém o tipo de update
$update_type = $telegram->getUpdateType();

// Obtém informações básicas
$chat_id = $telegram->ChatID();
$user_id = $telegram->UserID();
$username = $telegram->Username();
$text = $telegram->Text();

// Trata mensagens de texto
if ($update_type == Telegram::MESSAGE) {
    
    // Comando /start
    if ($text == '/start') {
        $keyboard = $telegram->buildInlineKeyBoard([
            [
                $telegram->buildInlineKeyboardButton('📋 Menu', '', 'menu'),
                $telegram->buildInlineKeyboardButton('❓ Ajuda', '', 'help')
            ],
            [
                $telegram->buildInlineKeyboardButton('🌐 Site', 'https://example.com')
            ]
        ]);
        
        $telegram->sendMessage([
            'chat_id' => $chat_id,
            'text' => "Olá, $username! Bem-vindo ao bot! 🎉",
            'reply_markup' => $keyboard
        ]);
    }
    
    // Comando /help
    elseif ($text == '/help') {
        $telegram->sendMessage([
            'chat_id' => $chat_id,
            'text' => "*Comandos disponíveis:*\n\n" .
                     "/start - Iniciar o bot\n" .
                     "/help - Mostrar esta ajuda\n" .
                     "/echo [texto] - Repetir mensagem",
            'parse_mode' => 'Markdown'
        ]);
    }
    
    // Comando /echo
    elseif (strpos($text, '/echo ') === 0) {
        $echo_text = substr($text, 6);
        $telegram->sendMessage([
            'chat_id' => $chat_id,
            'text' => "🔊 *Você disse:* " . $echo_text,
            'parse_mode' => 'Markdown'
        ]);
    }
}

// Trata callbacks de botões inline
elseif ($update_type == Telegram::CALLBACK_QUERY) {
    $callback_data = $telegram->Callback_Data();
    $callback_id = $telegram->Callback_ID();
    
    if ($callback_data == 'menu') {
        $telegram->answerCallbackQuery([
            'callback_query_id' => $callback_id,
            'text' => 'Menu selecionado!'
        ]);
        
        $telegram->sendMessage([
            'chat_id' => $chat_id,
            'text' => '📋 *Menu Principal*\n\nEscolha uma opção acima.',
            'parse_mode' => 'Markdown'
        ]);
    }
    
    elseif ($callback_data == 'help') {
        $telegram->answerCallbackQuery([
            'callback_query_id' => $callback_id,
            'text' => 'Abrindo ajuda...'
        ]);
        
        $telegram->sendMessage([
            'chat_id' => $chat_id,
            'text' => 'Use /help para ver os comandos disponíveis.'
        ]);
    }
}

// Trata fotos enviadas
elseif ($update_type == Telegram::PHOTO) {
    $telegram->sendMessage([
        'chat_id' => $chat_id,
        'text' => '📸 Foto recebida! Obrigado por compartilhar.'
    ]);
}

// Trata documentos
elseif ($update_type == Telegram::DOCUMENT) {
    $telegram->sendMessage([
        'chat_id' => $chat_id,
        'text' => '📄 Documento recebido!'
    ]);
}

// Responde ao Telegram
echo $telegram->respondSuccess();
```

---

## 🔧 Configuração de Webhook

### Configurar Webhook

```php
<?php
require_once 'Telegram.php';

$telegram = new Telegram('SEU_BOT_TOKEN');
$result = $telegram->setWebhook('https://meusite.com/bot.php');

print_r($result);
```

### Remover Webhook

```php
<?php
require_once 'Telegram.php';

$telegram = new Telegram('SEU_BOT_TOKEN');
$result = $telegram->deleteWebhook();

print_r($result);
```

---

## 📚 Links Úteis

- [Documentação Oficial da API do Telegram](https://core.telegram.org/bots/api)
- [BotFather - Criar Bots](https://t.me/BotFather)
- [Telegram Bot Payments](https://core.telegram.org/bots/payments)
- [Inline Bots](https://core.telegram.org/bots/inline)

---

## 📄 Licença

Esta classe é fornecida "como está", sem garantias de qualquer tipo.

**Autor Original:** Gabriele Grillo
