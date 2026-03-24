# Análise Estatística de Salários em Dados 📊

> Um projeto de análise exploratória e estatística descritiva focado em entender como variáveis como cargo, país, nível de experiência e ano influenciam os salários de profissionais da área de dados ao redor do mundo.

---

## 📋 Índice
- [Sobre](#sobre)
- [Recursos](#recursos)
- [Instalação](#instalação)
- [Uso](#uso)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Contribuição](#contribuição)
- [Licença](#licença)

---

## 📖 Sobre

Este projeto tem como objetivo aplicar técnicas de estatística descritiva em um conjunto de dados contendo informações sobre profissionais da área de dados ao redor do mundo. A ideia é utilizar ferramentas de análise exploratória e visualização para entender como diferentes fatores impactam o salário desses profissionais.

**Para quem é:**
- Analistas de dados
- Cientistas de dados
- Especialistas em RH de tecnologia
- Estudantes de ciência de dados

**Problema vs. Solução:**
- **Problema:** Falta de clareza sobre como variáveis demográficas e profissionais impactam a remuneração na área de dados.
- **Solução:** Análise estatística que extrai insights relevantes sobre a remuneração, permitindo comparações entre países, níveis de experiência e tipos de contratação.

---

## 🚀 Recursos

- ✅ Análise exploratória de dados salariais globais
- ✅ Visualização de tendências por país e ano
- ✅ Comparação de salários por nível de experiência (Entry, Mid, Senior, Executive)
- ✅ Análise por tipo de contrato (CLT, freelancer, etc.)
- ✅ Insights sobre impacto do tamanho da empresa no salário
- ✅ Código reutilizável e bem documentado

---

## 🛠️ Instalação

### Pré-requisitos

Antes de começar, certifique-se de ter instalado:

```bash
# Python 3.8+
python --version

# pip ou uv (recomendado)
pip --version
# ou
uv --version
```

### Configuração do Ambiente

```bash
# Usando uv (recomendado)
uv sync

# Ou usando pip virtualenv
python -m venv venv
source venv/bin/activate  # Linux/Mac
# ou
venv\Scripts\activate     # Windows
pip install -r requirements.txt
```

---

## 📚 Uso

### Executando o Notebook de Análise

```bash
# Ativar ambiente virtual (se necessário)
source venv/bin/activate

# Abrir o notebook no Jupyter
jupyter notebook notebooks/respostas.ipynb

# Ou usar o terminal para executar células
python -m ipykernel install --user --name=python3
```

### Exemplo de Uso do Dataset

```python
import pandas as pd

# Carregar dados
df = pd.read_csv('data/raw/salario_profissionais_dados.csv')

# Verificar estrutura
print(df.head())
print(df.info())
```

---

## 📁 Estrutura do Projeto

```
.
├── data/
│   └── raw/
│       ├── salario_profissionais_dados.csv
│       └── salario_profissionais_dados.zip
├── instructions/
│   └── Desafio Analise Estatistica Dados.md
├── notebooks/
│   └── respostas.ipynb
├── pyproject.toml
├── README.md
└── uv.lock
```

---

## 🤝 Contribuição

Contribuições são bem-vindas! Siga o fluxo:

1. **Fork** este repositório
2. Crie uma branch (`git checkout -b feature/nome`)
3. Faça suas alterações e teste
4. Envie um Pull Request

### Regras de Estilo

- Use `black` para formatação de código
- Siga as convenções do projeto
- Adicione testes quando possível
- Documente novas funcionalidades

---

## 📊 Dados Disponíveis

| **Coluna** | **Descrição** |
| --- | --- |
| `work_year` | Ano de referência do salário |
| `experience_level` | Nível de experiência (EN, MI, SE, EX) |
| `employment_type` | Tipo de contrato |
| `job_title` | Cargo ocupado |
| `salary_in_usd` | Salário anual em dólares |
| `employee_residence` | País de residência |
| `company_location` | Localização da empresa |
| `company_size` | Tamanho da empresa (S, M, L) |

### Legenda das Categorias

**Nível de Experiência:**
- **EN** - Entry-level / Iniciante
- **MI** - Mid-level / Intermediário
- **SE** - Senior-level / Sênior
- **EX** - Executive-level / Executivo

**Tamanho da Empresa:**
- **S** - Pequena empresa
- **M** - Média empresa
- **L** - Grande empresa

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

```
MIT License

Copyright (c) 2026 [Wellorzzon Novais]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 📞 Contato

Para dúvidas ou sugestões:
- **Email:** [well.orz.zon@gmail.com](mailto:well.orz.zon@gmail.com)
- **GitHub Issues:** Abra uma issue no repositório

---