# Quem Vigia o Vigia Mais MT?

**Projeto de comunicação pública sobre vigilância, dados biométricos e direitos civis em Mato Grosso.**

Site: três páginas HTML estáticas, otimizadas para celular, destinadas a leitura via QR code instalado próximo a câmeras do programa Vigia Mais MT em Cuiabá e Várzea Grande.

---

## Origem

Este projeto nasceu de uma abordagem policial na Praça da Universidade Federal de Mato Grosso (UFMT), em maio de 2026. O estudante abordado estava meditando. A justificativa foi uma "denúncia anônima". Nenhuma suspeita concreta foi apresentada.

A abordagem levou à pesquisa sobre o totem da Polícia Militar instalado no campus — parte do Programa Vigia Mais MT — e ao conjunto de documentos, contratos e análises que fundamentam este projeto.

---

## O que é o Vigia Mais MT

Programa instituído pela Lei Estadual 11.766/2022, que instala câmeras de videomonitoramento em todos os 142 municípios de Mato Grosso. Todas as imagens são centralizadas no Centro Integrado de Operações de Segurança Pública (CIOSP), em Cuiabá.

A partir de 2024, o programa passou a operar reconhecimento facial biométrico — tecnologia não mencionada na lei que criou o programa.

---

## O que este projeto afirma — e com base em quê

Cada alegação neste projeto tem classificação de evidência correspondente. O material original completo está em `relatorio_osint_vigia_mais_mt.xml` (neste repositório).

### Alegações verificadas com fonte primária

| Alegação | Fonte |
|---|---|
| Pregão 10/2022 contratou apenas hardware Intelbras, sem mencionar reconhecimento facial ou biometria | Edital PE 10/2022/SESP-MT — sesp.mt.gov.br |
| Software VMS é Sentry/Multiway | App "Vigia Mais MT" (Google Play: br.com.sentry.vms.mt) + Termo de Referência municipal de Campos de Júlio |
| Reconhecimento facial é fornecido pela FacePass Soluções de Acesso Ltda | ARP 004/2025/SESP-MT, Diário Oficial MT nº 28.968, p. 242-243, 10/04/2025 |
| Câmeras com FR embarcado são Hikvision | ARP 004/2025, Item 001 — Alerta Sistemas |
| FacePass tem capital social de R$5.000 | CNPJ 34.487.799/0001-04 — Receita Federal |
| Marcos Machado Pereira entrou como administrador da FacePass em 08/04/2025 | QSA CNPJ 34.487.799/0001-04 |
| ODARA Participações entrou como sócia da FacePass em 08/04/2025 | QSA CNPJ 34.487.799/0001-04 |
| ARP 004/2025 assinada em 09/04/2025 | Diário Oficial MT nº 28.968 |
| Renato de Paiva Pereira é sócio-administrador fundador da ODARA e representante da FacePass na ARP | QSA CNPJ 30.649.922/0001-95 e ARP 004/2025 |
| FacePass declarou à ANPD que trata biometria com base em consentimento específico | Política de Privacidade FacePass, seção N.1 — facepassbrasil.com.br (última atualização 03/07/2025) |
| AWS é operador técnico dos dados biométricos | Política de Privacidade FacePass, seção N.5 |
| 90,5% dos presos por reconhecimento facial no Brasil em 2019 eram negros | CESeC / Rede de Observatórios da Segurança, 151 prisões monitoradas |
| NIST: falsos positivos 10–100× maiores para afro-americanos vs. caucasianos | NISTIR 8280, Grother, Ngan, Hanaoka — 2019 |
| Smart Sampa não reduziu criminalidade mensurável em SP | CESeC/Panóptico, agosto 2025 — reportado pelo G1 |
| SSP-BA declarou que programa de FR "não tem efeito direto nos índices de violência" | Dissertação UFC, Antonio Luis dos Santos Filho, 2024 |
| A palavra "biométrico" não aparece na Lei 11.766/2022 | Texto integral da lei — bancodeleis.unale.org.br |
| Portaria MJSP 961/2025 veda FR em tempo real em espaços públicos com exceções taxativas | Portaria assinada em 24/06/2025 — DOU 30/06/2025 |

### Alegações plausíveis mas não comprovadas com documentação primária

- A proporção de prisões por FR vs. OCR (107 vs. 151, jan/2025–mar/2026) vem de balanço oficial da SESP-MT reproduzido pelo MídiaNews — fonte única, sem auditoria independente.
- O motor algorítmico real do reconhecimento facial (se embarcado Hikvision ou plataforma FacePass) não foi identificado em documentos públicos.
- O Termo de Referência técnico do Pregão 001/2025 — que especificaria FAR, FRR e critérios de precisão demográfica — não foi recuperado em bases públicas.
- O vínculo societário entre Vilance Soluções Financeiras (56.305.753/0001-60) e a rede FacePass/ODARA não foi documentado com o QSA da Vilance.

### Alegações não sustentadas que o projeto evita

- "O programa é ilegal." — Não há tese vinculante do STF ou STJ sobre reconhecimento facial em espaços públicos. A zona jurídica é de ambiguidade, não de ilegalidade clara.
- Qualquer atribuição de intenção discriminatória a indivíduos específicos — o projeto analisa estruturas e efeitos documentados, não motivações pessoais.

---

## Sobre as empresas e pessoas mencionadas

Este projeto menciona razões sociais, CNPJs e nomes de representantes que constam em documentos públicos: Diário Oficial do Estado de Mato Grosso, bases da Receita Federal, atas de registro de preços e políticas de privacidade publicadas pelas próprias empresas.

Todas essas informações são de acesso público por determinação legal (Lei 12.527/2011 — Lei de Acesso à Informação; Decreto 8.777/2016 — Política de Dados Abertos). Nenhuma informação privada foi utilizada.

As análises sobre estrutura societária, capital social e timing contratual são baseadas exclusivamente nesses documentos públicos. O projeto não atribui intenção de irregularidade a nenhuma pessoa — apenas documenta fatos verificáveis e aponta questões que merecem apuração por órgãos competentes (TCE-MT, ANPD, MP-MT).

**Se qualquer pessoa ou empresa mencionada quiser apresentar documentação que corrija, complemente ou contradiga as informações aqui publicadas, o contato está disponível via Issues neste repositório. Correções serão feitas com a mesma transparência com que as afirmações originais foram feitas.**

---

## Decisões de design com razões explícitas

### Sem links externos nas páginas HTML

As três páginas não contêm links para fontes externas. Isso foi uma decisão deliberada de experiência do usuário: o contexto de uso é QR code em espaço público, leitura em celular simples, com conexão potencialmente limitada e atenção fragmentada. Links externos interromperiam o fluxo de leitura e poderiam não carregar. As fontes estão listadas no rodapé de cada página e completas neste README.

### Sem call-to-action de filiação ou doação

O projeto não pede que o leitor assine nenhum documento, entre em nenhum grupo ou doe para nenhuma causa. A ação solicitada é informação: ler, verificar, conversar.

### Tensões apresentadas, não resolvidas

A página 3 apresenta explicitamente duas posições sobre o que fazer (reforma institucional vs. crítica sistêmica) sem hierarquizá-las. Essa é uma decisão ética, não de indecisão: a divergência entre pesquisadores e ativistas sobre esse tema é real, e o leitor merece avaliá-la por conta própria.

### Limites das ferramentas teóricas são nomeados

Os conceitos teóricos usados na página 3 (Harvey, Zuboff, Patel/Moore, Ferdinand, Foucault) foram desenvolvidos fora do Brasil e para realidades que não são idênticas à de Cuiabá. Isso está dito explicitamente na página. Quando a teoria não encaixa na realidade local, a prioridade é a realidade local.

---

## Estrutura do repositório

```
index.html       — Página 1: O que o sistema faz e como afeta populações negras e pobres
pagina2.html     — Página 2: A lei que criou o programa e seus cinco pontos cegos
pagina3.html     — Página 3: Por que sistemas que não funcionam continuam crescendo — teoria e tensões
relatorio_osint_vigia_mais_mt.xml  — Base factual completa em formato estruturado
README.md        — Este documento
```

---

## Fontes primárias completas

**Documentos legais e contratos**
- Lei Estadual 11.766/2022 — https://bancodeleis.unale.org.br/Arquivo/Documents/legislacao/image/MT/L/L117662022.pdf
- ARP 003/2022/SESP-MT — https://www.sesp.mt.gov.br/atas-de-registro-de-precos
- Edital PE 10/2022/SESP-MT — https://www.sesp.mt.gov.br/documents/4713378/17668646/EDITAL+PE+N%C2%BA+10+-+Registro+de+Pre%C3%A7o+05614.2022.pdf
- ARP 004/2025/SESP-MT — Diário Oficial MT nº 28.968, 10/04/2025 (arquivo PDF incluído neste repositório)
- Portaria MJSP 961/2025 — DOU 30/06/2025

**Registros empresariais (Receita Federal)**
- FacePass Soluções de Acesso Ltda — CNPJ 34.487.799/0001-04
- ODARA Participações e Investimentos Ltda — CNPJ 30.649.922/0001-95
- Vilance Soluções Financeiras Ltda — CNPJ 56.305.753/0001-60

**Política de privacidade**
- FacePass — https://facepassbrasil.com.br (seção LGPD, última atualização 03/07/2025)

**Aplicativos oficiais**
- "Vigia Mais MT" no Google Play — https://play.google.com/store/apps/details?id=br.com.sentry.vms.mt
- "Vigia Mais MT" na App Store — https://apps.apple.com/br/app/vigia-mais-mt/id6446584709

**Pesquisa acadêmica e institucional**
- NISTIR 8280 (viés demográfico em reconhecimento facial) — https://nvlpubs.nist.gov/nistpubs/ir/2019/NIST.IR.8280.pdf
- Buolamwini & Gebru, "Gender Shades" (2018) — https://proceedings.mlr.press/v81/buolamwini18a.html
- CESeC / Rede de Observatórios, 90,5% de presos negros — https://cesecseguranca.com.br/artigo/levantamento-revela-que-905-dos-presos-por-monitoramento-facial-no-brasil-sao-negros/
- CESeC / Panóptico, Smart Sampa sem eficácia (2025) — https://g1.globo.com/sp/sao-paulo/noticia/2025/08/01/reconhecimento-facial-do-smart-sampa-nao-reduziu-criminalidade-na-cidade-de-sp-diz-estudo.ghtml
- Dissertação UFC (Antonio Luis dos Santos Filho, 2024) — https://repositorio.ufc.br/handle/riufc/79129
- DPU + CESeC, "Mapeando a Vigilância Biométrica" (2025) — https://direitoshumanos.dpu.def.br/relatorio-da-dpu-e-cesec-alerta-para-riscos-do-reconhecimento-facial-na-seguranca-publica/
- Radar Tecnológico nº 2 — ANPD (biometria, 2024) — https://www.gov.br/anpd/pt-br/centrais-de-conteudo/documentos-tecnicos-orientativos/radar-tecnologico-biometria-anpd-1.pdf
- Agência Pública, falha no Dia da Mulher (2025) — https://apublica.org/2025/03/vigia-mais-mt-ataque-no-dia-da-mulher-expoe-falha-de-sistema-de-vigilancia-estadual/
- Intercept Brasil, racismo algorítmico — https://www.intercept.com.br/2019/11/21/presos-monitoramento-facial-brasil-negros/
- The Conversation, opacidade dos sistemas de FR — https://theconversation.com/erros-abusos-injusticas-maioria-dos-sistemas-de-reconhecimento-facial-no-brasil-atua-sem-transparencia-256417

**Jurisprudência**
- STJ cassou 78 decisões por FR — https://www.metropoles.com/brasil/em-um-ano-stj-cassou-78-decisoes-baseadas-em-reconhecimento-facial
- Decisão trabalhista suspendendo FR na EBC — https://www.sjpdf.org.br/noticias-teste/4938-justica-suspende-biometria-facial-na-ebc-e-exige-relatorio-de-impacto-previsto-na-lgpd

**Referências teóricas usadas na página 3**
- David Harvey — acumulação por despossessão (*O Novo Imperialismo*, 2003)
- Shoshana Zuboff — capitalismo de vigilância (*The Age of Surveillance Capitalism*, 2019)
- Raj Patel & Jason W. Moore — vidas baratas (*A History of the World in Seven Cheap Things*, 2017)
- Malcom Ferdinand — colonialidade e modernidade (*Une écologie décoloniale*, 2019)
- Evgeny Morozov — crítica ao Big Data (*Big Tech*, 2018)
- Michel Foucault — genealogia da vigilância (*Surveiller et Punir*, 1975)

---

## Metodologia e ferramentas utilizadas

Este projeto foi produzido com assistência significativa de ferramentas de inteligência artificial. A transparência sobre isso é parte da integridade metodológica que o projeto reivindica para outros.

### Claude (Anthropic — claude.ai)

Usado para:
- Análise crítica do documento original sobre o Vigia Mais MT (identificação de alegações não sustentadas, conflação entre capacidade declarada e real, aplicação imprópria de teorias)
- Análise de documentos primários: ARP 004/2025/SESP-MT (PDF do Diário Oficial), política de privacidade da FacePass, Lei 11.766/2022, dissertação UFC 2024
- Construção do relatório OSINT estruturado em XML
- Redação integral das três páginas HTML
- Redação deste README

**Implicação epistêmica:** Claude pode alucinar referências, confundir datas, e produzir análises que parecem sólidas mas contêm erros. Todas as alegações classificadas como "verificadas" foram conferidas pelo pesquisador humano nas fontes primárias indicadas. As alegações classificadas como "plausíveis mas não comprovadas" permanecem nessa categoria precisamente porque a verificação independente não foi possível.

### Perplexity AI

Usado para três blocos de pesquisa web estruturada, com prompts cuidadosamente redigidos para distinguir tipos de evidência:
1. Arquitetura contratual real do programa (hardware, software, valores, fornecedores)
2. Evidências empíricas de viés racial e prisões indevidas no Brasil
3. Marco regulatório aplicável (LGPD, Portaria MJSP 961/2025, jurisprudência STF/STJ)

Os resultados foram analisados e criticados — incluindo a identificação de alegações que o Perplexity retornou sem suporte adequado.

**Implicação epistêmica:** Resultados de pesquisa web automatizada têm vieses de ranqueamento, podem retornar fontes de advocacy como neutras, e têm data de corte de conhecimento. Cada resultado relevante foi rastreado à fonte primária antes de incorporação.

### Gemini (Google)

Mencionado como alternativa quando créditos do Perplexity se esgotaram no terceiro bloco de pesquisa. O terceiro bloco foi conduzido no modo Pro Search do Perplexity — Gemini não foi efetivamente utilizado nesta pesquisa.

---

### Por que declarar isso importa

Um projeto que questiona a opacidade algorítmica de um sistema de vigilância pública e não declara suas próprias ferramentas algorítmicas seria — no mínimo — inconsistente. A diferença entre o uso de IA neste projeto e o uso de IA no Vigia Mais MT não é a ferramenta: é a transparência sobre ela, o controle humano sobre as decisões, e a possibilidade de auditoria e contestação pública de cada alegação produzida.

## O que ainda falta verificar

Estas são lacunas documentais identificadas que não foram resolvidas antes da publicação:

1. **Contrato SESP-MT × Sentry/Multiway** — O instrumento que formaliza o uso da plataforma "Muralha Digital" pelo CIOSP não foi localizado em bases públicas. LAI pendente.
2. **Termo de Referência do Pregão 001/2025** — Especificações técnicas de FAR/FRR e critérios de precisão demográfica do sistema de reconhecimento facial. LAI pendente.
3. **QSA da Vilance Soluções Financeiras** (CNPJ 56.305.753/0001-60) — O quadro societário não foi verificado. A empresa compartilha domínio de e-mail com a FacePass mas o vínculo formal não está documentado.
4. **Qualquer caso de identificação errônea especificamente pelo Vigia Mais MT em MT** — A subnotificação é sistêmica e documentada pelo CESeC como padrão nacional. A ausência de casos públicos não significa ausência de casos.

---

## Licença

Domínio público. Distribua, adapte, reimprima, traduza. Sem restrições.

Se usar partes deste material, uma referência à origem é apreciada — não obrigatória.

---

*Cuiabá, Mato Grosso, 2026.*  
*Pesquisa documental independente. Sem afiliação política ou partidária.*
