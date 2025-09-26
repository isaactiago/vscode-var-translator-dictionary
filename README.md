# Glossário de Programação Inglês → Português

Este repositório contém um **dicionário de termos de programação** com traduções do inglês para o português, incluindo **variáveis e métodos comuns**.  
Ele foi criado para ser utilizado em extensões de VS Code, ferramentas de aprendizado ou qualquer projeto que precise mostrar traduções de termos de código de forma rápida.

O arquivo principal é o [`dictionary.json`](dictionary.json), que contém objetos no seguinte formato:

```json
{
  "nomeDoTermo": {
    "traducao": "tradução em português",
    "explicacao": "breve explicação ou contexto do termo"
  }
}
```
# Objetivo

- Fornecer traduções rápidas de termos de programação.
- Ajudar desenvolvedores que estão aprendendo inglês técnico.
- Servir como base para extensões e ferramentas de desenvolvimento.

---

# Como contribuir

Você pode ajudar a tornar este dicionário mais completo adicionando novos termos, variáveis e métodos.

## Passo a passo

1. **Fork** este repositório.
2. **Clone** o fork para sua máquina:

```bash
git clone https://github.com/seu-usuario/seu-fork.git


Abra o arquivo dictionary.json e adicione novos termos seguindo o padrão:

"nomeDoTermo": {
  "traducao": "tradução em português",
  "explicacao": "breve explicação ou contexto do termo"
}


Salve o arquivo, faça commit e envie para o seu fork:

git add dictionary.json
git commit -m "Adicionando novos termos ao dicionário"
git push origin main


Abra um Pull Request neste repositório original para que suas contribuições sejam incorporadas.

Recomendações

Prefira traduções curtas e diretas.

Tente adicionar uma explicação contextual quando possível.

Evite duplicar termos já existentes.

Licença

Este projeto é open source e qualquer contribuição é bem-vinda!
Sinta-se à vontade para usar o dicionário em suas extensões ou projetos, respeitando a licença.

Obrigado por contribuir e ajudar a comunidade de desenvolvedores a entender melhor termos de programação em inglês!

