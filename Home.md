
# Documentação do Código

## Estrutura do Código

### 1. Classe `Bloco`

#### Descrição:
A classe `Bloco` representa uma unidade básica de armazenamento no disco simulado. Cada bloco pode conter um caractere e um ponteiro para o próximo bloco, que faz parte do arquivo armazenado.

```python
class Bloco:
    def __init__(self, caractere=None, proximo_bloco=None):
        self.caractere = caractere  # O caractere armazenado no bloco
        self.proximo_bloco = proximo_bloco  # Ponteiro para o próximo bloco
```

- **`caractere`**: Armazena o conteúdo de um arquivo (um caractere por bloco).
- **`proximo_bloco`**: Aponta para o próximo bloco onde a continuação do arquivo está armazenada. Se for `None`, significa que esse bloco é o último do arquivo.

### 2. Classe `Arquivo`

#### Descrição:
A classe `Arquivo` armazena as informações de cada arquivo criado no disco, como o nome, o tamanho e os blocos de disco utilizados.

```python
class Arquivo:
    def __init__(self, nome, tamanho, endereco):
        self.nome = nome  # Nome do arquivo
        self.tamanho = tamanho  # Tamanho do arquivo (número de caracteres)
        self.endereco = endereco  # Lista dos blocos que armazenam o arquivo
```

- **`nome`**: Nome do arquivo que será usado para identificá-lo.
- **`tamanho`**: Tamanho do arquivo, que corresponde ao número de blocos que ele ocupa no disco.
- **`endereco`**: Lista de blocos ocupados pelo arquivo no disco, representando sua localização.

### 3. Classe `Disco`

#### Descrição:
A classe `Disco` gerencia o sistema de arquivos no disco simulado. Ela mantém os blocos de memória e a tabela de arquivos, permitindo criar, ler e excluir arquivos.

```python
class Disco:
    def __init__(self):
        self.blocos = [Bloco() for _ in range(32)]  # Cria 32 blocos de memória vazios
        self.tabela_arquivos = []  # Lista para armazenar informações dos arquivos
        self.ponteiro = None  # Variável para percorrer os blocos de um arquivo
```

- **`blocos`**: Representa o disco com 32 blocos de memória (inicialmente vazios).
- **`tabela_arquivos`**: Tabela que contém informações sobre os arquivos armazenados no disco.
- **`ponteiro`**: Usado para percorrer a sequência de blocos de um arquivo ao ler ou excluir.

#### Funções:

1. **`imprimir_disco()`**:
   Exibe o estado atual do disco, mostrando os blocos e a tabela de arquivos.

   ```python
   def imprimir_disco(self):
       # Imprime o estado de cada bloco do disco
   ```

2. **`obter_blocos_livres(tamanho)`**:
   Retorna uma lista com blocos livres suficientes para armazenar o arquivo.

   ```python
   def obter_blocos_livres(self, tamanho):
       # Retorna blocos disponíveis
   ```

3. **`criar_arquivo(nome, conteudo)`**:
   Cria um arquivo no disco, armazenando seu conteúdo nos blocos livres.

   ```python
   def criar_arquivo(self, nome, conteudo):
       # Armazena o arquivo em blocos livres
   ```

4. **`excluir_arquivo(nome)`**:
   Exclui um arquivo do disco e libera seus blocos de memória.

   ```python
   def excluir_arquivo(self, nome):
       # Libera os blocos ocupados pelo arquivo
   ```

5. **`ler_arquivo(nome)`**:
   Lê e exibe o conteúdo de um arquivo armazenado no disco.

   ```python
   def ler_arquivo(self, nome):
       # Lê e imprime o conteúdo do arquivo
   ```

### 4. Função `menu()`

#### Descrição:
Esta função cria um menu interativo para o usuário, permitindo a escolha de opções como criar, excluir ou ler arquivos, e exibir o estado do disco.

```python
def menu():
    disco = Disco()

    while True:
        print("\n----- Menu -----")
        # Exibe opções para o usuário
```

- As opções do menu incluem:
  - **Criar arquivo**
  - **Exibir estado do disco**
  - **Excluir arquivo**
  - **Ler arquivo**
  - **Sair do sistema**

### 5. Função `main`

#### Descrição:
A função `main` inicia o programa, executando o menu interativo quando o script é rodado diretamente.

```python
if __name__ == "__main__":
    menu()
```

---

## Fluxo de Execução

1. O programa inicia exibindo o menu com opções.
2. O usuário escolhe uma opção (criar, ler, excluir ou exibir o disco).
3. Dependendo da escolha, o programa executa as operações correspondentes:
   - Ao **criar um arquivo**, o sistema aloca blocos livres para armazenar seu conteúdo.
   - Ao **exibir o disco**, o estado atual do disco e dos arquivos é mostrado.
   - Ao **excluir um arquivo**, os blocos ocupados pelo arquivo são liberados.
   - Ao **ler um arquivo**, o conteúdo armazenado é exibido no terminal.
