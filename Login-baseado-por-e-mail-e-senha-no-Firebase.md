Login baseado por e-mail e senha no Firebase.
Após conectar seu aplicativo ao Firebase, você deve permitir a autenticação usando e-mail e senha. Para isso acessa o console do Firebase na aba 'Authentication' acesse a guia 'MÉTODO DE LOGIN' clique o método 'E-mail/senha' e então clique em salvar.
Para criar um usuário ou se autenticar na aplicação a partir de um usuário já existente, usando o espaço de nome do firebase use o serviço .auth()
Para criar uma nova conta passe como parâmetro o e-mail e a senha para o método createUserWithEmailAndPassword, assim como no exemplo abaixo.
firebase.auth().createUserWithEmailAndPassword('meu_email@mail.com', 'minha_senha').catch(function(error) 
{
  // Espaço para tratamento de erros.
  var errorCode = error.code;
  var errorMessage = error.message;
});
Para se autenticar passe como parâmetro o e-mail e a senha para o método signInWithEmailAndPassword, assim como no exemplo abaixo.

firebase.auth().signInWithEmailAndPassword('meu_email@mail.com', 'minha_senha').catch(function(error) {
  / // Espaço para tratamento de erros.
  var errorCode = error.code;
  var errorMessage = error.message;
});