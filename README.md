# Frequency Tool

Ferramenta web para professores da UNIVEL acompanharem presença e engajamento de alunos em aulas online realizadas na plataforma ELOS (BigBlueButton).

## Como usar

1. Abra o arquivo `Frequency_tool.html` diretamente no navegador.
2. Clique em **"1. Carregar Lista Oficial"** e selecione o arquivo `NomeRAFaltas.txt` com a pauta da turma.
3. Clique em **"2. Carregar Aula"** e selecione o arquivo de participantes exportado da plataforma ELOS.

A tabela exibirá cada aluno com seu status de presença, tempo online, uso de microfone e câmera, interações no chat e um score de engajamento calculado automaticamente.

---

## Como obter os arquivos necessários

### 1. Lista Oficial da Turma (`NomeRAFaltas.txt`)

> Origem: **Plataforma AVA** 
https://ava.univel.br/login 

1. Acesse a plataforma AVA e navegue até **Ferramentas**.
2. Selecione a sua turma de alunos.
3. Copie a listagem de alunos exibida.
4. Cole em um editor de texto e salve o arquivo com o nome `NomeRAFaltas.txt`.

O arquivo deve estar no formato separado por tabulação, com as colunas: **Nome**, **RA** e **Faltas**.

---

### 2. Dados da Aula (`Aula-01.txt`)

> Origem: **Plataforma ELOS**
https://elos.vc/univel/

1. Ao finalizar sua aula na plataforma ELOS, clique em **Download da lista de participantes**.
2. Isso irá baixar automaticamente um arquivo `Aula-01.txt` com os dados de participação da aula.
3. Use esse arquivo na etapa 3 do carregamento da ferramenta.


### 3. Revisão

> A revisão é necessária pois os nomes referentes aos alunos na plataforma ELOS é controlado pelos alunos, ou seja, não são padronizados. Em alguns casos impossibilitando um binding direto com a informação providas pelo AVA.