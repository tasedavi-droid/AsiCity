# AsiCity

App de ouvidoria urbana feito em Flutter com Firebase. A ideia é o morador abrir o app, registrar um problema da cidade (buraco na rua, poste apagado, lixo acumulado) e ver o que os outros estão reportando.

Cada report tem uma categoria (infraestrutura, iluminação, segurança, trânsito, limpeza ou outros) e uma descrição. Os outros usuários podem curtir, comentar e responder comentários, e cada report tem um chat próprio. Também tem um chat geral da comunidade. Só quem criou o report consegue editar ou apagar.

O login é com e-mail e senha pelo Firebase Auth, e as telas principais ficam atrás de um AuthGuard. Os dados ficam no Firestore: `reports` guarda `likes` e `comments`, os comentários guardam `replies`, e as conversas ficam em `chats/{id}/messages`. O estado é gerenciado com Provider.

## Rodando

Precisa de um projeto no Firebase com Authentication (e-mail e senha) e Firestore ativados. Gere o `lib/firebase_options.dart` com `flutterfire configure` e depois:

```
flutter pub get
flutter run
```
