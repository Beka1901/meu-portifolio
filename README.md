# meu-portifolio<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Meu Portfólio</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
  <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.10.5/font/bootstrap-icons.css" rel="stylesheet">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <!-- Cabeçalho -->
  <header class="text-center my-5">
    <h1>Meu Portfólio</h1>
    <p>Projetos desenvolvidos para social media e web design</p>
  </header>

  <!-- Seção de projetos -->
  <div class="container">
    <div class="row justify-content-center">
      <!-- Projeto 1 -->
      <div class="col-md-4 mb-4">
        <div class="card text-center">
          <img src="https://via.placeholder.com/150" class="card-img-top rounded-circle mx-auto mt-3" alt="Projeto 1">
          <div class="card-body">
            <h5 class="card-title">Projeto 1</h5>
            <button type="button" class="btn btn-link" data-bs-toggle="modal" data-bs-target="#modal1">
              Detalhes
            </button>
          </div>
        </div>
      </div>

      <!-- Projeto 2 -->
      <div class="col-md-4 mb-4">
        <div class="card text-center">
          <img src="https://via.placeholder.com/150" class="card-img-top rounded-circle mx-auto mt-3" alt="Projeto 2">
          <div class="card-body">
            <h5 class="card-title">Projeto 2</h5>
            <button type="button" class="btn btn-link" data-bs-toggle="modal" data-bs-target="#modal2">
              Detalhes
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- Modais -->
  <!-- Modal Projeto 1 -->
  <div class="modal fade" id="modal1" tabindex="-1" aria-labelledby="modal1Label" aria-hidden="true">
    <div class="modal-dialog">
      <div class="modal-content">
        <div class="modal-header">
          <h5 class="modal-title" id="modal1Label">Projeto 1</h5>
          <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Fechar"></button>
        </div>
        <div class="modal-body">
          Projeto 1: Criação de posts para redes sociais usando Canva e planejamento de campanhas.  
          <br>Tecnologias: Canva, Photoshop, Instagram.
        </div>
        <div class="modal-footer">
          <a href="#" class="btn btn-primary"><i class="bi bi-github"></i> GitHub</a>
        </div>
      </div>
    </div>
  </div>

  <!-- Modal Projeto 2 -->
  <div class="modal fade" id="modal2" tabindex="-1" aria-labelledby="modal2Label" aria-hidden="true">
    <div class="modal-dialog">
      <div class="modal-content">
        <div class="modal-header">
          <h5 class="modal-title" id="modal2Label">Projeto 2</h5>
          <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Fechar"></button>
        </div>
        <div class="modal-body">
          Projeto 2: Desenvolvimento de página de vendas simples no WordPress com design limpo.  
          <br>Tecnologias: WordPress, HTML, CSS.
        </div>
        <div class="modal-footer">
          <a href="#" class="btn btn-primary"><i class="bi bi-github"></i> GitHub</a>
        </div>
      </div>
    </div>
  </div>

  <!-- Footer -->
  <footer class="text-center py-4 mt-5 bg-light">
    <p>Feito por Beka | <i class="bi bi-envelope"></i> email@exemplo.com</p>
  </footer>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
