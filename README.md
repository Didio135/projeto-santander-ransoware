# Simulação Controlada de Ransomware — Santander Cibersegurança

Projeto prático desenvolvido no âmbito do curso **Santander – Cibersegurança do Zero à Prática**, com o objetivo de compreender o funcionamento de ataques de ransomware, seu impacto em sistemas de arquivos e as estratégias de prevenção, detecção e recuperação.

> ⚠️ **Aviso Ético e Legal:** Todo o desenvolvimento e os testes foram executados exclusivamente em **ambiente isolado e controlado** (máquinas virtuais sem acesso a redes de produção ou dados reais), com finalidade estritamente educacional e defensiva. Não utilize estes conceitos fora de laboratórios autorizados.

## 🎯 Objetivos de Aprendizagem
- Compreender o ciclo de vida de um ransomware (descoberta, criptografia, nota de resgate e recuperação).
- Observar na prática como operações em massa de arquivos afetam o sistema operacional.
- Analisar vetores de mitigação, permissões, backups imutáveis e resposta a incidentes.

## 🧪 Ambiente de Laboratório
- **Isolamento:** Máquina virtual dedicada (snapshot prévio para restauração rápida).
- **Arquivos de teste:** Diretório fictício sem dados sensíveis.
- **Stack / Ferramentas:** *(adicione aqui a linguagem ou scripts usados, ex.: Python, VMware/VirtualBox)*

## 🛡️ Defesa, Detecção e Mitigação
- **Prevenção:** Princípio do menor privilégio, bloqueio de execução não autorizada e atualização constante.
- **Detecção:** Monitoramento de alterações anômalas em arquivos, logs de auditoria e EDR/AV.
- **Recuperação:** Regra de backup (ex.: 3-2-1), testes periódicos de restore e isolamento imediato do host.

## 📚 Contexto
Projeto desenvolvido durante a trilha de cibersegurança do Santander, reforçando fundamentos de Threat Modeling, Blue Team e análise comportamental.
