Business Intelligence – Desafio Final
Período: 2026.1 · Apresentação: 11/06/2026
Equipe: Esther Laurentino (01608685), Guilherme Henrique (01461533), José Renato Didier (01588968), Natasha M. Teixeira (01653487) e Vinícius Barbosa Lima (01602567)
1. O Problema
Crianças e adolescentes submetidos a internações prolongadas podem ter o processo de aprendizagem interrompido, o que aumenta o risco de defasagem educacional e de afastamento do ambiente escolar.
Além dos desafios ligados à saúde, as famílias enfrentam preocupações emocionais e dificuldades para manter a continuidade do desenvolvimento educacional dos pacientes.
2. O Projeto
O projeto se organiza em três eixos:
• Monitoramento: acompanhar de forma sistemática o progresso pedagógico das crianças internadas.
• Bem-estar: avaliar constantemente o estado emocional e o nível de engajamento durante as sessões.
• Personalização: direcionar estratégias de ensino com Inteligência Artificial e gamificação sob medida.
3. O que o Projeto Engloba
A solução é composta por quatro componentes encadeados:
1.  Extração (ETL): coleta dados do DataSUS e da Classe Figueira, aplicando limpeza e anonimização rigorosa.
2.  Mineração e Machine Learning: aplica Processamento de Linguagem Natural e algoritmos de segmentação aos dados brutos.
3.  Data Warehouse: grava os dados consolidados em um banco SQLite, modelado em Esquema Estrela.
4.  Dashboard: exporta os dados em JSON para consumo leve e instantâneo pela interface HTML/JS.
4. Inteligência Artificial
Mineração Social (NLP)
Coleta de hashtags e processamento de linguagem natural para analisar a recepção pública do projeto nas redes sociais.
Machine Learning (K-Means)
Algoritmo de clusterização que agrupa automaticamente os pacientes por nível de engajamento escolar.
Intervenção precisa
Os modelos permitem identificar rapidamente quais alunos precisam de estratégias pedagógicas diferenciadas.
5. Modelagem Dimensional: Esquema Estrela
Tabela fato
A tabela central FATO_SESSOES_PEDAGOGICAS guarda os dados quantitativos de cada sessão. Ela consolida medidas como tempo de duração, notas de engajamento e os indicadores do projeto: ICE (Índice de Continuidade Escolar) e TAD (Taxa de Alfabetização Digital).
Principais campos: id_sessao, duracao_minutos, engajamento_score, palavras_produzidas, interacoes_ia, indice_continuidade_escolar, taxa_alfabetizacao_digital, bem_estar_emocional, delta_nivel e houve_progresso.
Dimensões
As tabelas ao redor descrevem quem, quando e como a sessão ocorreu:
Dimensão
Descrição
Atributos principais
DIM_TEMPO
Quando a sessão ocorreu
data_completa, ano, trimestre, mês, semana do ano, dia, dia da semana, fim de semana
DIM_PACIENTE
Quem participou
faixa etária, diagnóstico, grupo diagnóstico, enfermaria, município de origem, sexo, dias de internação
DIM_MODALIDADE
Como a sessão foi realizada
modalidade, tipo, usa IA, componente principal
DIM_NIVEL_ALFABETIZACAO
Nível de alfabetização
nível, ordem, descrição
A dimensão de Nível de Alfabetização é usada duas vezes (nível inicial e nível final), permitindo comparar diretamente o nível do paciente no início e no fim da atividade.
6. Conformidade com a LGPD
• Anonimização: nenhum dado de identificação direta da criança (como nome ou CPF) é extraído ou armazenado no banco analítico.
• Criptografia: uso de hashes criptográficos irreversíveis (SHA-256) para substituir os identificadores reais dos prontuários médicos.
• Acesso restrito: segregação de acesso por perfis, com painéis distintos e auditados para gestores, pesquisadores acadêmicos e extensionistas.
7. Dashboard
7.1 Indicadores gerais (2025)
Indicador
Valor
Observação
Pacientes atendidos
198
em 2025
Total de sessões
1.000
47,3% com progresso
ICE médio geral
0,487
Meta: 0,65
TAD médio geral
0,545
Meta: 0,60
Engajamento médio
0,698
Moderado-alto
Bem-estar emocional
0,749
Bom
Sessões com progresso
473
47,3%
Sentimento social
28%
Positivo
7.2 Segmentação de pacientes (K-Means)
A segmentação automática usa ICE, TAD e interações com a IA.
Cluster
Pacientes
ICE médio
Ação sugerida
Alto engajamento
106 (53%)
0,78
Avançar para produção autoral
Engajamento moderado
92 (47%)
0,52
Intensificar suporte com IA
Insight acionável: 47% dos pacientes estão no cluster moderado, e é sugerida triagem para intervenção pedagógica diferenciada na UTI Pediátrica e na Cardiologia.
7.3 Progresso por enfermaria
Percentual de sessões com avanço de nível de alfabetização:
Enfermaria
Progresso
Clínica Geral
60%
Oncologia
52%
Nefrologia
49%
Cardiologia
25%
UTI Pediátrica
22%
O ICE também é analisado por modalidade (Co-criação, Quiz, Leitura IA, Sensorial e Produção), comparando ICE médio e TAD médio de cada uma.
7.4 Mineração social
Foram coletados 300 posts (#AlegrIA e afins), com engajamento total de 47.295 (likes, RTs e respostas). A distribuição de sentimento foi: positivo 28% (84 posts), neutro 56% (168 posts) e negativo 16% (48 posts).
Hashtag
Posts
Engajamento médio
Tom
#CriancaInternada
52
162
Misto
#AlegrIA
44
171
Positivo
#ClasseHospitalar
40
155
Positivo
#IMIP
38
157
Misto
#HumanizacaoHospitalar
36
149
Positivo
#EducacaoHospitalar
35
161
Neutro
7.5 Análise OLAP e visão materializada
O painel oferece análise OLAP com drill-down interativo: ao clicar em uma enfermaria, é possível ver o detalhe mensal por ano e métrica (por exemplo, ICE médio). A visão materializada VM_PROGRESSO_MENSAL, com atualização mensal automática, apresenta por mês e enfermaria o número de sessões, ICE médio, TAD médio, percentual de progresso e status (Acima da meta, Na meta ou Abaixo).
7.6 Simulador What-if
O simulador permite ajustar parâmetros e ver o impacto projetado nos KPIs:
• Carga horária de IA (min/sessão);
• Sessões por semana (por paciente);
• Engajamento médio projetado;
• Percentual de modalidades com IA generativa.
Com os parâmetros de exemplo (20 min/sessão, 3 sessões por semana, engajamento 0,70 e 60% de modalidades com IA), a projeção mostra ICE de 0,487, TAD de 0,610 e 47,3% de sessões com progresso.
7.7 Painel de conformidade LGPD
Requisito
Artigo LGPD
Status
Anonimização de pacientes (SHA-256)
Art. 12
Implementado
Consentimento dos responsáveis legais
Art. 14
Documentado
Base legal: pesquisa em saúde pública
Art. 7º
Aprovado pelo CEP
Acesso por perfil de usuário
Art. 46
Em implantação
Protocolo de notificação de incidentes
Art. 48
Definido
Auditoria de acessos ao DW
Art. 37
Em implantação
8. Considerações Finais
O projeto integra ETL, mineração de dados, Machine Learning e um Data Warehouse em Esquema Estrela para apoiar a continuidade educacional de crianças internadas. Os resultados mostram que o ICE (0,487) e o TAD (0,545) ainda estão abaixo das metas de 0,65 e 0,60, e que há grande variação entre enfermarias: Cardiologia e UTI Pediátrica têm os menores percentuais de progresso e são as prioridades de intervenção. A recepção pública nas redes é predominantemente neutra (56%), e o tratamento de dados segue as exigências da LGPD, com dois requisitos ainda em implantação (acesso por perfil e auditoria de acessos).
