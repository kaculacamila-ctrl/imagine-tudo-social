# 🧞 Imagine Tudo Social — Mulheres que Imaginam

MVP low-code do **Desafio 3: Tecnologia para o Impacto Social**. Ele organiza as inscrições nas oficinas gratuitas de empreendedorismo do projeto social da **Imagine Tudo**, a loja das três irmãs criada no Desafio 01.

🔗 **MVP publicado:** https://imagine-tudo-social.vercel.app
📁 **Repositório:** https://github.com/kaculacamila-ctrl/imagine-tudo-social

## 👥 Integrantes

- Camila Barreto

## 📌 Problema identificado

As inscrições chegavam pelo WhatsApp e eram anotadas num caderno. Nomes se perdiam, ninguém sabia quantas vagas sobravam em cada oficina e a lista de espera era feita de cabeça. Quando alguém desistia, a vaga ficava vazia porque ninguém lembrava quem era a próxima.

## 👩‍👧 Público afetado

- **Mulheres da comunidade** que querem empreender e ficavam sem resposta.
- **Equipe voluntária** do projeto, que perdia horas organizando listas e respondendo mensagens.

## 💡 Solução proposta

Um site com formulário de inscrição ligado ao **Google Forms** e ao **Google Sheets**. A planilha é o banco de dados, e fórmulas automáticas fazem o trabalho que era manual: geram o protocolo, controlam as vagas, montam a lista de espera e liberam a vaga para a próxima quando alguém cancela. Um painel mostra tudo em tempo real.

## ✨ Principais funcionalidades

| Requisito do desafio | Como foi atendido |
|---|---|
| Interface funcional | Site responsivo (celular, tablet e computador) com as seções Projeto, Oficinas, Inscrição, Acompanhar, Painel e Equipe |
| Formulário | Formulário de inscrição com validação (nome, WhatsApp, e-mail, bairro, oficina e negócio), que envia para o Google Forms |
| Banco de dados | Planilha **Google Sheets** "Inscricoes (equipe)", que recebe as respostas do Forms |
| Workflow automatizado | Fórmulas (ARRAYFORMULA, MAP, COUNTIFS) geram o protocolo **IT-0001**, conferem as vagas e definem o status **Confirmada** ou **Lista de espera**. Quando a equipe marca uma inscrição como **Cancelada**, a 1ª da lista de espera vira **Confirmada** sozinha |
| Visualizar e acompanhar os dados | Vagas por oficina com barra de progresso, indicadores, tabela com busca e filtros por oficina e status, e consulta pelo protocolo |
| Integração | Site → Google Forms → Google Sheets → planilha pública (IMPORTRANGE) → site |
| Controle de status | Confirmada, Lista de espera, Presente, Concluiu, Cancelada |
| Privacidade | Telefones e e-mails ficam só na planilha privada da equipe. O site lê uma planilha pública separada, com nome abreviado (ex.: "Maria S."), bairro, oficina e status |

## ⚙️ Como funciona (workflow)

```
Participante preenche o formulário no site
        ↓
Google Forms recebe e grava na planilha "Inscricoes (equipe)"   ← banco de dados
        ↓
Aba "Painel": fórmulas geram protocolo e status
  • se ainda há vaga na oficina → Confirmada
  • se a oficina está cheia     → Lista de espera
  • equipe marca "Cancelada"    → a 1ª da lista de espera é confirmada
        ↓
Aba "Oficinas": conta ocupadas, livres e em espera
        ↓
Planilha pública (IMPORTRANGE, sem telefone/e-mail)
        ↓
Site mostra vagas, indicadores, tabela e consulta por protocolo
```

## 🎯 Resultado esperado

- Nenhuma inscrição perdida: tudo fica salvo na planilha.
- Resposta na hora para a participante, com protocolo e status.
- Vagas e lista de espera sempre atualizadas, sem contar à mão.
- Menos retrabalho e mais transparência para a equipe decidir.

## 🛠️ Tecnologias

HTML, CSS e JavaScript · Google Forms · Google Sheets (fórmulas e IMPORTRANGE) · GitHub · Vercel

## ▶️ Como testar

1. Abra o MVP e preencha a inscrição. A oficina **Precificação sem medo** tem só 2 vagas, para mostrar a lista de espera funcionando.
2. Veja o resultado com protocolo e status, e confira o painel atualizado.
3. Consulte o status pelo protocolo na seção **Acompanhe sua inscrição**.

---

## 🤖 Uso de Inteligência Artificial

### Prompt utilizado

```
Estou criando um MVP low-code para o projeto social "Imagine Tudo Social", que oferece
oficinas gratuitas de empreendedorismo para mulheres da comunidade. Hoje as inscrições
chegam pelo WhatsApp e são anotadas no papel. Crie uma aplicação com formulário de
inscrição, banco de dados no Google Sheets, um workflow automático que gere protocolo,
confira as vagas de cada oficina e coloque na lista de espera quando lotar (liberando a
vaga para a próxima quando alguém cancelar) e um painel com indicadores, filtros e status.
Use as cores e fontes da Imagine Tudo e proteja os dados pessoais das participantes.
```

### Objetivo

Usei a IA (Claude, da Anthropic) para estruturar o problema e a solução, sugerir os campos do formulário, montar as fórmulas do workflow na planilha, criar a interface responsiva e escrever esta documentação. Testei o formulário, a lista de espera e a troca de status, e ajustei textos e regras para ficarem coerentes com o problema.

---

© 2026 Imagine Tudo · Feito com sonho por três irmãs
