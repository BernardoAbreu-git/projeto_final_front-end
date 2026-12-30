# SchoolSys (front-end)

Interface web de um sistema escolar, feita em React. Foi o projeto final do curso técnico em Desenvolvimento de Sistemas do SENAI Palhoça.

O projeto foi feito em dupla: eu fiquei com o front-end e meu colega com o back-end, que está em [projeto_final_BackEnd](https://github.com/BIXPART/projeto_final_BackEnd).

## O que o sistema faz

O usuário entra com nome e senha, e o menu muda conforme o cargo dele:

| Cargo | Páginas no menu |
| --- | --- |
| Administrador | Dashboard, Usuários, Turmas, Matrículas, Notas e Perfil |
| Professor | Dashboard, Minhas Turmas, Notas e Perfil |
| Aluno | Dashboard, Notas e Perfil |

Administradores cadastram, editam e excluem usuários, turmas, matrículas e notas. Professores fazem o mesmo com turmas e notas. Alunos só consultam as notas. Todas as listagens têm campo de busca.

O login usa JWT. O token fica salvo no navegador e vai junto em cada requisição. Se a API responder que ele não vale mais, o usuário volta para a tela de login.

## Tecnologias

- React 19 e Vite
- React Router
- Tailwind CSS
- Axios
- SweetAlert2


## Como rodar

É preciso ter o Node.js instalado (20.19 ou mais recente) e o back-end rodando em `http://localhost:3000`.

```bash
git clone https://github.com/BernardoAbreu-git/projeto_final_front-end.git
cd projeto_final_front-end
npm install
npm run dev
```

Depois é só abrir o endereço que aparecer no terminal, normalmente `http://localhost:5173`.

Se a API estiver em outro endereço, troque o `baseURL` em `src/services/Api.js`.

## Pastas principais

```
src/
  components/   botões, tabelas, modais, menu lateral
  context/      dados do usuário logado
  pages/        uma página para cada tela
  routes/       rotas e bloqueio de quem não fez login
  services/     comunicação com a API
```

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE).
