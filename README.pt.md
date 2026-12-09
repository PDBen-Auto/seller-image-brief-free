# Brief de imagens de vendedor Free

<!-- product-guide:20261209:start -->

## Quando escolher este fluxo

### `seller-image-brief-free`

Para vendedores que encomendam fotos: até três fichas FABE conectam dúvidas, provas, tomadas e aceitação, além de prompts genéricos.

**Resultado e limites do caso.** Mesa de porta traseira sintética e conceito IA: dúvidas → até três briefs; sem prova de ajuste ou fotos reais. Caso completo em chinês; versão inglesa independente indisponível.

[Entrada oficial do Skill](https://github.com/PDBen-Auto/seller-image-brief-free/blob/main/docs/downloads/seller-image-brief-free/SKILL.md) · [Caso em chinês](https://pdben-auto.github.io/seller-image-brief-free/first-use/index.html)

<!-- product-guide:20261209:end -->


[简体中文](README.zh-CN.md) | [English](README.en.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Português](README.pt.md)

Use o idioma explicitamente solicitado; caso contrário, siga o idioma do pedido. Preserve comandos, identificadores, chaves JSON, valores enumerados, unidades e citações originais. Distinga traduções e originais. Não deduza país, moeda ou jurisdição pelo idioma. Leia as referências detalhadas relevantes e mantenha todas as verificações e autorizações existentes.

## Instalação e utilização

Transfira ou clone o repositório e copie o diretório do Skill indicado, com as suas references, scripts, assets e demais dependências existentes, para o diretório de Skills do ambiente. Preserve o nome e SKILL.md. Mudar o idioma da documentação não exige outra instalação. Os comandos são opções, não provas de instalação ou ativação.

```sh
git clone https://github.com/PDBen-Auto/seller-image-brief-free.git
```

## Brief de imagens de vendedor Free

`seller-image-brief-free`

Planear até três imagens comerciais distintas com factos e avaliações fornecidos segundo FABE; entregar instruções executáveis, não imagens geradas.

Diretório do Skill: `skills/seller-image-brief-free`

**Fundamento e dependências**

Agente/modelo que leia texto/CSV/tabelas e factos do produto. Sem conta/API/rede externa no núcleo; custos do modelo dependem do ambiente. Alegações públicas exigem provas e regras atuais.

**Entradas**

Produto/categoria/versão/mercado obrigatórios. Avaliações permitidas, fotos/medidas/testes, idioma/formato opcionais. Máximo três imagens. Aviso de melhoria desativável por pedido ou SELLER_IMAGE_NO_UPSELL=1 quando disponível.

**Saídas**

Conversa/Markdown: âmbito probatório, perguntas do comprador, até três fichas F/A/B/E, composição, ângulo, texto breve, estado, aceitação e incógnitas.

[Procedimento · Limites e condições de interrupção · Exemplo de pedido](skills/seller-image-brief-free/references/i18n/pt.md)

> Use `$seller-image-brief-free` — Mostrar divisórias de um organizador com factos do produto; sem teste não afirmar impermeabilidade; responda em português e preserve as provas, os dados desconhecidos e os limites de autorização.

## Cobertura linguística e validação

Este guia localizado cobre objetivo, requisitos, entradas, saídas, passos, exemplos e limites; não traduz todas as referências linha por linha. Referências técnicas detalhadas, casos históricos, erros de scripts, interfaces de exemplo e imagens mantêm o idioma original e podem ser explicados a pedido. Verificam-se estrutura, ligações e restrições essenciais; não se afirma revisão por falantes nativos de cada idioma.

Antes da entrega, confira entradas, provas, valores em falta, ficheiros e critérios de conclusão originais. Assinale como não verificados os passos não executados; o sucesso de um script não valida conclusões comerciais.
