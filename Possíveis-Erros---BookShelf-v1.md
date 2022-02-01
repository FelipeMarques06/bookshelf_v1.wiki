# Lista de Erros para os Usuários do BookShelf ![](https://github.com/victoricoma/bookshelf_v1/blob/main/src/assets/imagens/ShelfBook.png?raw=true)

### [BK-ER001] E-mail inválido – Login de Usuário
O erro será exibido caso o Usuário informe um e-mail inválido no momento de fazer login.
<br>
### [BK-ER002] Usuário não encontrado – Login de Usuário
O erro será exibido caso o Usuário informe um e-mail que de fato exista, porém não está cadastrado previamente no banco de dados do BookShelf.
<br>
### [BK-ER003] Senha não confere – Login de Usuário
O erro será exibido caso a senha informada pelo Usuário seja incorreta, ou seja, não esteja previamente cadastrada pelo Usuário no BookShelf.
<br>
### [BK-ER004] Ocorreu um erro – Login de Usuário
O erro será exibido caso aconteça algum erro eventual não listado.
<br>
### [BK-ER005] E-mail inválido – Cadastro de Usuário
O erro será exibido caso o Usuário informe um e-mail inválido ou inexistente.
<br>
### [BK-ER006] E-mail já cadastrado – Cadastro de Usuário
O erro será exibido caso o Usuário tente fazer outro cadastro com um e-mail já cadastrado previamente no banco de dados do BookShelf.
<br>
### [BK-ER007] A senha deve ter 6 ou mais caracteres – Cadastro de Usuário
O erro será exibido caso o Usuário tente criar uma senha com menos de 6 caracteres para a sua conta no BookShelf.
<br>
### [BK-ER008] Enviado! Confira seu e-mail – Recuperação de conta
Um link de recuperação de senha será enviado para o e-mail cadastrado pelo Usuário no BookShelf, para que ele consiga cadastrar uma nova senha de acesso.
<br>
### [BK-ER009] E-mail informado não encontrado! – Recuperação de conta
O erro será exibido caso o Usuário tente informar um e-mail diferente do que foi previamente cadastrado no BookShelf. Essa é uma medida de segurança para evitar que a conta do BookShelf do Usuário seja roubada.
<br>