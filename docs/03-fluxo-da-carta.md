# Como a carta anda no CMS

```
Gerente escreve (Coordenador ajuda)  →  Gerente envia  →  Aprovador Central (CGE) aprova  →  Portal
                                                       ↘  devolve com apontamentos  →  Pendente de correção  →  volta ao Gerente
```

O **Gerente** é o Gerente de Serviços da Resolução CGE/MS 103/2024 (arts. 7º e 8º): responde pela carta do órgão,
escreve, cria nova versão e envia. O Coordenador ajuda no rascunho. Fonte dos perfis: repositório
`padrao-servicos-plataforma`, `docs/liberacao-modulos.md` (16/12/2026).

| Situação | Quem age |
|---|---|
| Salvo como rascunho | Coordenador, Gerente ou Administrador editam |
| Enviado para aprovação | Gerente ou Administrador enviaram; o Gerente pode cancelar o envio |
| Publicado | Aprovador Central aprovou; publica na hora (não há agendamento) |
| Pendente de correção | Aprovador Central devolveu, com o motivo de cada campo |

Regras que aparecem no guia:
- Só existe **um rascunho** por carta.
- Nova versão publicada substitui a anterior, que vai para o histórico.
- Aprovar publica na hora.

## Revisão com IA (prevista para fevereiro)

TO BE v2: botão "Revisar com IA" no rascunho; a IA sugere texto mais simples por campo; o Coordenador ou o Gerente
aceita, ajusta ou mantém; a carta ganha nota de 0 a 100 de linguagem simples, que a CGE vê ao aprovar. PBI #1356778.
