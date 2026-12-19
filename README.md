# -GuardAI-Agente-Inteligente-para-Ciberseguran-a-e-An-lise-de-Vulnerabilidade
Análise da vulnerabilidade EternalBlue (MS17‑010), estudando risco, exploração e formas de mitigação, seguindo a metodologia de um profissional de cibersegurança.
Análise da vulnerabilidade EternalBlue (MS17‑010), estudando risco, exploração e formas de mitigação, seguindo a metodologia de um profissional de cibersegurança.
# 🛡️ GuardAI: Agente Inteligente para Cibersegurança e Análise de Vulnerabilidade
 ## 📚 Curso
 Formação em Cibersegurança
 ## 👤 Aluno
 Marcos
 ## 🎯 Objetivo
 Praticar a análise de uma vulnerabilidade seguindo a metodologia de um profissional de segurança, utilizando o estudo da falha **EternalBlue (MS17‑010 / CVE‑2017‑0144)** para compreender a detecção, exploração e medidas de proteção.
 ## 🔍 Vulnerabilidade Analisada
 **EternalBlue — MS17‑010**
 Trata‑se de uma falha crítica no protocolo **SMBv1** do sistema Windows. O sistema fazia um cálculo incorreto ao receber pacotes especialmente maliciosos, permitindo a **execução remota de código** sem a necessidade de senha ou login. Essa vulnerabilidade ficou mundialmente conhecida por ser o principal vetor de propagação do ransomware **WannaCry**, que infectou milhões de computadores no mundo inteiro.
 ## 📊 Nível de Risco
 **Crítica (CVSS: 9,8 / 10)**
 - Pode ser explorada remotamente, sem autenticação
 - O atacante consegue obter controle total da máquina com privilégios de sistema
 - Risco de instalação de malware, ransomware e roubo de dados
 ## ⚔️ Como funciona a exploração
 1. O atacante escaneia a rede procurando máquinas com a **porta 445** aberta e o SMBv1 ativado
 2. Envia um pacote especialmente criado para explorar o erro de cálculo no kernel do Windows
 3. Consegue executar comandos remotamente no computador alvo
 4. Instala malwares, criptografa arquivos ou rouba informações
 ## 🛡️ Medidas de Mitigação e Proteção
 1. **Instalar o patch oficial da Microsoft (MS17‑010)**
 2. **Desativar completamente o SMBv1** em todos os computadores
 3. **Bloquear a porta 445 no firewall** para a internet
 4. **Manter os sistemas sempre atualizados**
 5. **Realizar backups frequentes e offline**, como proteção contra ransomware
 ## 📸 Capturas de Tela
