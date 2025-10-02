# 📦 Dockerfile Jupyter

Um container Docker simples baseado em Ubuntu 22.04 para rodar projetos com Jupyter Notebook no VSCode ou em qualquer ambiente local.


---

## 🚀 O que esse container tem?

Este container vem com:

- Python 3
- pip
- Jupyter Notebook (sem autenticação)
- NumPy
- Matplotlib

---

## 🛠️ Como usar

### 1. 🔧 Construir a imagem

Execute o script `build.sh`:

```bash
./build.sh
```
Ou execute o comando abaixo:

```bash
docker build -t jupytercontainer:latest .
```

### 2. Coloque seus arquivos Python ou notebooks

Coloque seus notebooks ou scripts Python dentro de uma pasta. Exemplo: `~/meus-projetos-jupyter/`

### 3. Rodar o container com volume e porta

Dentro da pasta do seu projeto, faça:
```bash
docker run -p 127.0.0.1:8888:8888 -v "$(pwd)":/workspace jupytercontainer:latest
```
Isso:

- Expõe o Jupyter na porta 8888

- Monta a pasta atual no diretório /workspace do container

Acesse no navegador ou no Vscodium com a extensão Jupyter:
```bash
http://127.0.0.1:8888
```
