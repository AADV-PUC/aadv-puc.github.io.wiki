## Como fazer um deploy

No repositório, existem duas branches principais:
- `main`: Equivalente a um staging. Contém as alterações centralizadas dos PRs, mas não está no ar.
- `gh-pages`: Produção. Contém os dados que estão realmente presentes em https://aadv-puc.github.io/.

O GitHub automaticamente coloca no ar cada alteração nova na branch `gh-pages`.

Logo, para fazer um deploy, execute os seguintes comandos na pasta do repositório:
```bash
git checkout gh-pages        # Ir para a branch de deploy
git merge main               # Mesclar as alterações da main
git push                     # Enviar as alterações para o GitHub
```

Em alguns minutos as alterações já estarão presentes no site oficial.
