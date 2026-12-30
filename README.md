# Mercado Fácil — sistema de supermercado

**Aplicação web didática de gestão de produtos, estoque e compras, desenvolvida em Python com Flask e arquitetura MVC.**

O projeto simula o fluxo de um pequeno supermercado: do cadastro e controle de produtos à finalização de compras, registro de histórico e exportação de informações para Excel.

## Funcionalidades

- Cadastro, login e logout de usuários, com hash de senha e autenticação por sessão.
- CRUD de produtos, pesquisa e controle de estoque.
- Carrinho de compras armazenado na sessão.
- Finalização transacional com baixa automática de estoque.
- Histórico de compras e impressão de comprovantes.
- Exportação de produtos e compras para planilhas Excel (`.xlsx`).
- Interface responsiva para computador, tablet e celular.
- Testes automatizados dos fluxos principais.

## Tecnologias e conceitos

Python · Flask · SQLite · Jinja2 · HTML · CSS · openpyxl · pytest · MVC

## Arquitetura

```text
Projeto_Sistema_Supermercado/
├── app.py            # Fábrica da aplicação e middleware
├── config.py         # Configuração
├── database.py       # Banco e esquema SQLite
├── controllers/      # Rotas e Blueprints
├── models/           # Consultas e persistência
├── templates/        # Views Jinja2
├── static/           # Estilos
├── instance/         # Banco local criado na execução
├── exports/          # Diretório para exportações locais
└── tests/            # Testes de integração
```

Os Controllers recebem requisições e coordenam os Models; os Models concentram as regras de persistência e os templates representam a camada View. O middleware protege as páginas privadas.

## Como executar

Requisitos: Python 3.10 ou mais recente.

```bash
git clone https://github.com/kleber288/Projeto_Sistema_Supermercado.git
cd Projeto_Sistema_Supermercado
python -m venv .venv
```

Ative o ambiente virtual:

- Linux/macOS: `source .venv/bin/activate`
- Windows (PowerShell): `.\.venv\Scripts\Activate.ps1`

Depois:

```bash
python -m pip install -r requirements.txt
python app.py
```

Abra http://127.0.0.1:5000. Na tela de login, você pode cadastrar um usuário de demonstração para testar a aplicação localmente. O SQLite cria o banco e as tabelas necessários durante a inicialização.

## Testes

```bash
python -m pytest -q
```

A suíte contém testes de autenticação, proteção de páginas privadas, registro de compras, cadastro, edição/exclusão de produtos e exportações Excel. Os testes usam bancos temporários, preservando os dados da aplicação local.

## Decisões técnicas

- Valores monetários são armazenados em centavos (inteiros), evitando erros de arredondamento de ponto flutuante.
- A finalização da compra utiliza uma transação no banco para manter a consistência do estoque.
- Operações de exclusão, logout e finalização são feitas por POST.
- Planilhas são geradas em memória, evitando conflitos em exportações simultâneas.

## Segurança e uso

Este é um projeto didático para desenvolvimento local. Antes de qualquer exposição na internet, revise e remova as credenciais iniciais de demonstração, configure uma `SECRET_KEY` forte e privada, proteja o banco e utilize um servidor adequado à produção. Não publique arquivos de configuração com segredos, bancos locais ou planilhas exportadas com dados reais.

**Autor:** [Kleber da Silva Pires](https://github.com/kleber288) · [LinkedIn](https://www.linkedin.com/in/kleber-da-silva-pires-0b7176378/)
