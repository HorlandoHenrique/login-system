<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8" />
  <title>Cadastro de Usuários</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f2f2f2;
      padding: 30px;
    }

    .container {
      max-width: 500px;
      margin: auto;
      background: #fff;
      padding: 20px;
      border-radius: 8px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }

    label {
      display: block;
      margin-top: 10px;
      font-weight: bold;
    }

    input {
      width: 100%;
      padding: 8px;
      margin-top: 4px;
    }

    button {
      margin-top: 15px;
      padding: 10px;
      width: 100%;
      cursor: pointer;
    }

    .erro {
      color: red;
      font-size: 0.9em;
    }

    .sucesso {
      color: green;
      margin-top: 15px;
      font-weight: bold;
      text-align: center;
    }
  </style>
</head>
<body>
  <div class="container">
    <h2>🧾 Cadastro de Usuários</h2>

    <form id="formCadastro" novalidate>
      <label>Nome</label>
      <input type="text" id="nome" />
      <div class="erro" id="erroNome"></div>

      <label>Usuário</label>
      <input type="text" id="usuario" />
      <div class="erro" id="erroUsuario"></div>

      <label>Senha</label>
      <input type="password" id="senha" />
      <div class="erro" id="erroSenha"></div>

      <label>Email</label>
      <input type="email" id="email" />
      <div class="erro" id="erroEmail"></div>

      <label>Data de Nascimento</label>
      <input type="date" id="nascimento" />
      <div class="erro" id="erroIdade"></div>

      <button type="submit">Cadastrar</button>
    </form>

    <div id="mensagemSucesso" class="sucesso"></div>
  </div>

  <script>
    const form = document.querySelector("#formCadastro");

    form.addEventListener("submit", function (e) {
      e.preventDefault();

      limparErros();
      document.querySelector("#mensagemSucesso").textContent = "";

      try {
        const nome = document.querySelector("#nome").value.trim();
        const usuario = document.querySelector("#usuario").value.trim();
        const senha = document.querySelector("#senha").value.trim();
        const email = document.querySelector("#email").value.trim();
        const nascimento = document.querySelector("#nascimento").value;

        if (!nome) throw { campo: "nome", mensagem: "Nome é obrigatório." };
        if (!usuario) throw { campo: "usuario", mensagem: "Usuário é obrigatório." };
        if (senha.length < 6) throw { campo: "senha", mensagem: "Senha deve ter no mínimo 6 caracteres." };
        if (!email.includes("@")) throw { campo: "email", mensagem: "Email inválido." };
        if (!nascimento) throw { campo: "idade", mensagem: "Data de nascimento é obrigatória." };

        const idade = calcularIdade(nascimento);
        if (idade < 18) throw { campo: "idade", mensagem: "Você precisa ter 18 anos ou mais." };

        document.querySelector("#mensagemSucesso").textContent =
          "Cadastro realizado com sucesso! ✅";
        form.reset();
      } catch (erro) {
        mostrarErro(erro.campo, erro.mensagem);
      }
    });

    function calcularIdade(data) {
      const hoje = new Date();
      const nasc = new Date(data);
      let idade = hoje.getFullYear() - nasc.getFullYear();
      const mes = hoje.getMonth() - nasc.getMonth();

      if (mes < 0 || (mes === 0 && hoje.getDate() < nasc.getDate())) {
        idade--;
      }
      return idade;
    }

    function mostrarErro(campo, mensagem) {
      if (campo === "nome") document.querySelector("#erroNome").textContent = mensagem;
      if (campo === "usuario") document.querySelector("#erroUsuario").textContent = mensagem;
      if (campo === "senha") document.querySelector("#erroSenha").textContent = mensagem;
      if (campo === "email") document.querySelector("#erroEmail").textContent = mensagem;
      if (campo === "idade") document.querySelector("#erroIdade").textContent = mensagem;
    }

    function limparErros() {
      document.querySelectorAll(".erro").forEach((el) => (el.textContent = ""));
    }
  </script>
</body>
</html>
