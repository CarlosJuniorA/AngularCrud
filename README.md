CRUD em Angular
Projeto desenvolvido durante estudos de Angular, com o objetivo de praticar a construção de uma aplicação completa com as quatro operações básicas: Create, Read, Update e Delete.
📌 Sobre o Projeto
Aplicação front-end construída em Angular para gerenciamento de registros, consumindo uma API REST. O projeto explora conceitos fundamentais do framework, como componentes, serviços, roteamento, formulários reativos e comunicação HTTP.
🚀 Tecnologias Utilizadas

Angular (standalone components)
TypeScript
Angular Material — biblioteca oficial de componentes de UI baseada em Material Design
RxJS — programação reativa
HttpClient — consumo da API REST

⚙️ Funcionalidades

Listagem de registros com mat-table e paginação (mat-paginator)
Cadastro de novos itens via formulário reativo
Edição de registros existentes
Exclusão com diálogo de confirmação (MatDialog)
Validação de campos no formulário com mat-form-field e mat-error
Feedback visual de sucesso/erro com MatSnackBar

🛠️ Como Executar
bash# Clonar o repositório
git clone https://github.com/seu-usuario/seu-repositorio.git

# Entrar na pasta
cd seu-repositorio

# Instalar dependências
npm install

# Rodar a aplicação
ng serve
Acesse http://localhost:4200 no navegador.
📚 Aprendizados
Durante o desenvolvimento foram aplicados conceitos de:

Arquitetura de componentes standalone
Injeção de dependências com inject()
Signals para gerenciamento de estado reativo
Sintaxe de controle de fluxo (@if, @for)
Integração e customização de temas do Angular Material
Boas práticas de organização de pastas e serviços
