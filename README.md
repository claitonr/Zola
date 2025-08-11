# Biscoito Clone — Zola site scaffold

Arquivos de um site simples (estilo *inspirado*) para rodar localmente com Zola.

## Como usar

1. Baixe e extraia o zip.
2. Instale o Zola: https://www.getzola.org/documentation/getting-started/installation/
3. No diretório do site, rode:
   ```bash
   zola serve
   ```
4. Abra `http://127.0.0.1:1111` no navegador.

## Subir para git

```bash
cd path/to/biscoito_clone_zola
git init
git add .
git commit -m "Initial site scaffold"
# Crie um repo remoto no GitHub e depois:
git remote add origin git@github.com:SEU_USUARIO/SEU_REPO.git
git push -u origin main
```

Troque `config.toml` > `base_url` para o domínio real antes de rodar um deploy.
