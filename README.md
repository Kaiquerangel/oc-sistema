# OC · Sistema de Ordem de Carregamento v3.1

O projeto foi criado para resolver uma dificuldade real e diária do setor de suprimentos. O setor tinha muita dificuldade para gerar as ordens de carregamento, pois são muitas ordens geradas por dia e o processo era feito de forma manual. Isso consumia um tempo absurdo da equipe.

Para resolver esse problema, desenvolvi o **OC · Sistema**, uma aplicação web focada em produtividade, automação de preenchimento e geração instantânea de PDFs, rodando 100% no navegador do usuário.

## 🚀 O que o sistema resolve (Principais Funcionalidades)

A arquitetura do sistema foi pensada para eliminar a digitação repetitiva e garantir a segurança operacional:

* **Autopreenchimento Inteligente (Fuzzy Search):** Ao digitar parte do nome de uma usina, transportadora ou motorista, o sistema sugere o cadastro completo e autopreenche os campos relacionados (como CNPJs e CPFs), utilizando um algoritmo de busca aproximada (*fuzzy search*).
* **Geração Automatizada de Documentos:** Transforma os dados preenchidos em um PDF, com numeração sequencial automática e logomarca da empresa.
* **Módulo de Segurança (Motoristas Bloqueados):** Uma "blacklist" interna. Se o usuário tentar emitir uma ordem para um motorista que está na lista de bloqueados, o sistema exibe um alerta visual vermelho imediato informando o motivo, evitando carregamentos indevidos.
* **Gestão de Cadastros (CRUD):** Interface rápida para adicionar, editar ou excluir Motoristas, Placas, Produtos, Usinas, Transportadoras.
* **Sincronização via Backup (Export/Import):** Como o sistema é local, criei uma funcionalidade de exportar toda a base de dados em um arquivo `.json`. Isso permite que dois ou mais operadores mantenham seus sistemas sincronizados usando uma pasta de rede compartilhada, além de servir como backup de segurança.

## 🧠 Técnicas e Tecnologias Utilizadas

Este projeto foi construído **sem frameworks pesados** (como React ou Angular) no frontend e sem um servidor backend tradicional, adotando uma arquitetura **Local-First**. 

### 1. Vanilla JavaScript (ES6+) e Manipulação de DOM
Toda a lógica de interface, controle de estado e validação foi escrita em JavaScript puro. 
* **Técnica de Autocomplete Dinâmico:** Criei um autocomplete customizado que pontua as opções cadastradas com base no que o usuário digita (Fuzzy Score). Isso permite encontrar um motorista mesmo que o operador digite o sobrenome antes do nome.
* **Event Listeners e Debounce:** Uso intensivo de eventos para atualizar a interface em tempo real e aplicar máscaras de formatação (CPF, CNPJ) enquanto o usuário digita.

### 2. IndexedDB API (O "Backend" no Navegador)
A persistência de dados não usa o simples `localStorage` (que é limitado e lento para grandes volumes). Utilizei a **IndexedDB API**, um banco de dados NoSQL nativo do navegador.
* **Escalabilidade:** Suporta facilmente milhares de registros (Usinas, Ordens antigas, Motoristas) sem travar a interface.
* **(Promises/Async-Await):** Todas as operações de banco de dados (abrir conexão, inserir, buscar) foram encapsuladas em funções assíncronas baseadas em *Promises*, garantindo que a tela nunca congele enquanto o sistema busca uma ordem salva.
* **Indexação:** Criei índices específicos nas "Object Stores" (tabelas) para buscas rápidas (ex: busca direta pela `placa` do caminhão).

### 3. Geração Client-Side de PDF (jsPDF)
A biblioteca `jsPDF` foi incorporada para construir o documento final inteiramente no lado do cliente.
* **Técnica de Renderização Direta:** Em vez de converter HTML para imagem (o que perde qualidade e impede a cópia do texto), o PDF é desenhado elemento por elemento via código (`doc.text`, `doc.rect`, `doc.line`).
* **Design Preciso:** Posicionamento em milímetros, cálculo dinâmico de quebras de linha para observações grandes e inserção dinâmica da logo da empresa guardada em Base64.

### 4. CSS3 Moderno (Grid, Flexbox e Variáveis)
* **Variáveis CSS (`:root`):** Facilita a manutenção do tema (cores de marca, espaçamentos).
* **Responsividade e Layout:** Uso de CSS Grid para organizar o formulário (ex: 2, 3 ou 4 colunas dependendo do espaço) e Flexbox para alinhamentos internos. A aplicação adapta-se do formato desktop até telas menores caso seja aberta em um tablet na operação.

## 📦 Como Executar

Fácil implantação:
1. Faça o download ou clone o repositório.
2. Abra o arquivo `index.html` em qualquer navegador (Chrome, Edge, Firefox).
3. O banco de dados será criado automaticamente no seu navegador no primeiro acesso com alguns dados iniciais (*seed*).
4. O sistema já está pronto para gerar ordens!

## 👨‍💻 Autor

**Kaique Rangel**
*Estudante de Análise e Desenvolvimento de Sistemas*

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Kaiquerangel)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kaique-rangel/)

---
*Construído com o objetivo de eliminar tarefas manuais e otimizar processos através da tecnologia.*