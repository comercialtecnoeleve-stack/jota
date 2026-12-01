# Jota

Assistente pessoal de IA local para Windows.

- Pagina gratuita: https://comercialtecnoeleve-stack.github.io/jota/
- Release mais recente: https://github.com/comercialtecnoeleve-stack/jota/releases/latest

## Publicar uma nova versao

No Windows, execute:

```bat
construir_exe.bat
```

Depois crie uma tag:

```bat
git tag v1.1.1
git push origin v1.1.1
```

O workflow constroi o instalador no GitHub Actions e publica automaticamente em Releases.

O Jota usa Ollama local. O modelo e os dados ficam no computador do usuario.
