# Request <-> Response - English (Inglês)

http://localhost:3000/posts -> 80 HTTP or 443 HTTPS

HTTP is the scheme (HTTP, HTTPS, FTP, etc.), localhost is the host (google.com, otaviomiranda.com.br, etc.), 3000 is the TCP port used for the connection, and /posts is the path to the resource.

```
Read  Create  Update  Delete
GET / POST / PATCH / PUT / DELETE / HEAD / OPTIONS / CONNECT / TRACE

/auth/login          POST        Authenticate user          Public

/users/              POST        Create user                Public
/users/me            PATCH       Update user                JWT
/users/me            DELETE      Delete user                JWT
/users/me            GET         View user data             JWT
/users/me/password   PATCH       Update password            JWT

/posts/              GET         View all posts             Public
/posts/[id]          GET         View a post                Public
/posts/me            POST        Create post                JWT
/posts/me            GET         View a user's posts         JWT
/posts/me/[id]       GET         View a user's post          JWT
/posts/me/[id]       PATCH       Update a post              JWT
/posts/me/[id]       DELETE      Delete a post               JWT

/upload              POST        Upload image               JWT
/uploads/img.jpg     GET/NGINX   View image                 Public
```

# Request <-> Response - Português (Portuguese)

http://localhost:3000/posts -> 80 HTTP ou 443 HTTPS

O http é o esquema (HTTP, HTTPS, FTP, etc), localhost é o host (google.com,
otaviomiranda.com.br, etc), 3000 é a porta TCP usada para a conexão, e /post é o
path, o caminho do recurso.

```
Ler   Criar  Atualizar     Apagar
GET / POST / PATCH / PUT / DELETE / HEAD / OPTIONS / CONNECT / TRACE

/auth/login          POST        autenticar usuário      Aberta

/users/              POST        Criar usuário           Aberta
/users/me            PATCH       Atualizar usuário       JWT
/users/me            DELETE      Apagar usuário          JWT
/users/me            GET         Ver dados do usuário    JWT
/users/me/password   PATCH       Atualizar senha         JWT

/posts/              GET         Ver todos os posts      Aberta
/posts/[slug]        GET         Ver um post             Aberta
/posts/me            POST        Criar post              JWT
/posts/me            GET         Posts de um usuário     JWT
/posts/me/[id]       GET         Post de um usuário      JWT
/posts/me/[id]       PATCH       Atualizar um post       JWT
/posts/me/[id]       DELETE      Apagar um post          JWT

/upload              POST        Enviar imagem           JWT
/uploads/img.jpg     GET/NGINX   Ver imagem              Aberta
```