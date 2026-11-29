# Instituto Liebert

Projeto acadêmico AV3 — Análise Orientada a Objetos.

**Centro Universitário Jorge Amado — UNIJORGE**  
Curso de Ciência da Computação  
Professor: Celso Barreto da Silva  
Ano: 2026

## Vídeo-pitch

A apresentação demonstra o problema, a solução proposta, a inovação do encaixe assistido, os artefatos de modelagem e as principais decisões técnicas da equipe.

- [Assistir ao vídeo-pitch no YouTube](https://www.youtube.com/watch?v=TJHw7Ztatxo)
- [Apresentação em PowerPoint](pitch/Instituto_Liebert_Video_Pitch.pptx)
- [Apresentação em PDF](pitch/Instituto_Liebert_Video_Pitch.pdf)
- [Acessar os materiais do pitch](pitch/)

## Sobre o projeto

O Instituto Liebert é uma proposta de plataforma web destinada à gestão de profissionais da Psicologia, contemplando cadastros, controle de acesso, agenda, atendimentos, auditoria e notificações. O projeto apresenta um dossiê integrado de modelagem orientada a objetos para orientar uma futura implementação do sistema.

## Objetivos

- Centralizar informações administrativas e organizar disponibilidades e agendamentos.
- Prevenir conflitos de horários e controlar permissões de acesso.
- Preservar a confidencialidade das informações clínicas e o histórico de operações.
- Garantir rastreabilidade entre os artefatos de modelagem.

## Diferencial

A lista de espera com encaixe assistido permite identificar candidatos elegíveis para horários liberados por cancelamentos. A confirmação depende de um Administrador ou Psicólogo autorizado e de uma revalidação transacional das condições, preservando a decisão humana e a consistência da agenda.

## Artefatos produzidos

- 20 requisitos funcionais, 10 requisitos não funcionais e 20 regras de negócio.
- 20 especificações de casos de uso.
- 27 diagramas técnicos.
- 17 tabelas no modelo relacional e 21 invariantes.
- 31 cenários conceituais de validação.
- Matrizes de rastreabilidade, plano de qualidade e autoavaliação do processo.

## Organização dos diagramas

Consulte o [índice completo dos diagramas](diagramas/README.md) para acessar cada figura e suas fontes editáveis.

| Diretório | Diagramas |
|---|---|
| [Atividades](diagramas/atividades/) | ATV-01 |
| [Casos de uso](diagramas/casos-de-uso/) | UC-01 a UC-05 |
| [Classes](diagramas/classes/) | CL-01 a CL-04 |
| [Componentes](diagramas/componentes/) | CMP-01 |
| [Comunicação](diagramas/comunicacao/) | COM-01 |
| [Contexto](diagramas/contexto/) | CTX-01 |
| [DER](diagramas/der/) | DER-01 a DER-04 |
| [Implantação](diagramas/implantacao/) | IMP-01 |
| [Máquinas de estados](diagramas/maquinas-de-estados/) | EST-01 |
| [Objetos](diagramas/objetos/) | OBJ-01 |
| [Pacotes](diagramas/pacotes/) | PAC-01 |
| [Sequência](diagramas/sequencia/) | SEQ-01 a SEQ-05 |
| [Serviços e contratos](diagramas/servicos-e-contratos/) | SV-01 |

Cada categoria reúne as exportações PNG e as fontes SVG correspondentes. As pastas `classes` e `der` também contêm fontes DOT para edição com Graphviz.

## Documentação e apresentação

O dossiê de modelagem e os materiais do vídeo-pitch são entregáveis complementares. A organização prevista para publicação é `documentacao/` e `apresentacao/`, respectivamente, conforme os arquivos forem disponibilizados.

## Tecnologias e ferramentas de referência

- UML 2.x
- MySQL 8.4
- Graphviz e SVG
- Git e GitHub

## Referências normativas

ISO/IEC 25010:2023, ISO/IEC 25019:2023, família ISO/IEC 330xx, ISO/IEC/IEEE 12207:2026, ISO/IEC/IEEE 29148:2018, ISO/IEC/IEEE 42010:2022, ISO/IEC 19505-2:2012 e OMG UML 2.5.1. As referências históricas ISO/IEC 9126-1 e ISO/IEC 15504 e as aplicações das normas são detalhadas no dossiê.

## Integrantes

| Integrante | Responsabilidade principal |
|---|---|
| Luan Macedo Santos | Requisitos e casos de uso |
| Jorge Luís da Silva Brito | Domínio e persistência |
| Danielle de Jesus Leandro | Modelagem comportamental e UML |
| João Pedro Vidal Massaranduba | Arquitetura, qualidade e integração |

Todos os integrantes participaram coletivamente das atividades de pesquisa, modelagem e revisão.

## Controle de versões

O projeto foi desenvolvido inicialmente em ambiente local, com revisões realizadas ao longo do processo. O repositório foi criado na etapa de consolidação da entrega acadêmica, registrando a primeira versão consolidada dos artefatos. As alterações anteriores à criação do repositório não possuem histórico individualizado em Git.

## Limitações

Este projeto corresponde à modelagem acadêmica de uma solução, não constituindo uma aplicação executável. Não foram utilizados dados reais de pacientes nem realizados testes de produção.
