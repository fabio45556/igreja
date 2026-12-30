# Projeto Escala de Obreiros

Projeto criado para facilitar a montagem e a visualização da escala de voluntários da igreja.

## Como executar localmente

### Requisitos

- Java 17 ou superior instalado.
- Conexão com a internet na primeira execução, para baixar o Maven e as dependências do projeto.

Não é necessário instalar o Maven: o projeto inclui o Maven Wrapper (`mvnw`). Abra o terminal na pasta do projeto e execute:

**Linux ou macOS**

```bash
./mvnw spring-boot:run
```

**Windows (PowerShell ou Prompt de Comando)**

```powershell
.\mvnw.cmd spring-boot:run
```

Quando a aplicação iniciar, abra [http://localhost:8080/](http://localhost:8080/) no navegador para ver a escala. Para encerrar, pressione `Ctrl+C` no terminal.

A API também está disponível em:

- `http://localhost:8080/api/escala` — retorna os dados da escala.
- `http://localhost:8080/api/escala/gerar` — retorna um sorteio de exemplo.

Os dados exibidos vêm do arquivo `escala.csv`, localizado na pasta principal do projeto. Ao atualizar esse arquivo, mantenha as colunas na ordem `Data,Portaria,Som,Dirigente,Culto`.

## Funcionalidades em desenvolvimento

- Sorteio de voluntários de forma aleatória, evitando sobrecarregar a mesma pessoa.
- Restrições para voluntários que não podem atuar em determinadas funções, como portaria ou som.

## O que já foi feito

- Visualização responsiva da escala mensal carregada do CSV na página inicial (`/`).

## Resultado

Em comparação com o uso de uma planilha, a visualização da escala ficou mais responsiva e o tempo de preparação foi reduzido, sem precisar ajustar manualmente o tamanho de linhas e colunas.
