# 🔍 Auditoria de TI Empresarial

> Projeto acadêmico desenvolvido no curso de **Ciência da Computação**  
> Autor: **Brenno Robson Ferreira de Araújo**

---

## 📋 Descrição do Projeto

Este projeto consiste em uma **auditoria completa de TI** realizada em um ambiente empresarial simulado. O objetivo foi identificar e documentar toda a infraestrutura de hardware e software da organização, mapear a topologia de rede e apontar pontos fortes, pontos fracos e falhas de segurança, propondo melhorias e soluções.

---

## 🎯 Objetivos

- ✅ Realizar levantamento do inventário de **hardware** (computadores, servidores, switches, roteadores, impressoras, etc.)
- ✅ Realizar levantamento do inventário de **software** (sistemas operacionais, aplicações, licenças)
- ✅ Criar o **diagrama de redes** da empresa
- ✅ Identificar **pontos fortes** da infraestrutura atual
- ✅ Identificar **pontos fracos e vulnerabilidades** de segurança
- ✅ Propor **recomendações e melhorias**

---

## 🗂️ Estrutura do Projeto

```
📂 auditoria-ti/
├── 📄 README.md                    # Este arquivo
├── 📂 inventario/
│   ├── inventario-hardware.md      # Listagem de equipamentos físicos
│   └── inventario-software.md      # Listagem de sistemas e aplicações
├── 📂 redes/
│   └── diagrama-rede.png           # Diagrama da topologia de rede
├── 📂 seguranca/
│   ├── pontos-fortes.md            # Análise dos pontos fortes
│   ├── vulnerabilidades.md         # Falhas e vulnerabilidades encontradas
│   └── recomendacoes.md            # Plano de melhorias sugerido
└── 📂 relatorio/
    └── relatorio-final.pdf         # Relatório completo da auditoria
```

---

## 🖥️ Inventário de Hardware (Resumo)

| Equipamento | Quantidade | Observação |
|-------------|-----------|------------|
| Computadores Desktop | - | Levantamento realizado |
| Notebooks | - | Levantamento realizado |
| Servidores | - | Identificados e documentados |
| Switches | - | Mapeados na topologia |
| Roteadores | - | Mapeados na topologia |
| Impressoras | - | Inventariadas |

---

## 💻 Inventário de Software (Resumo)

| Software | Tipo | Status de Licença |
|----------|------|-------------------|
| Sistema Operacional | SO | Verificado |
| Antivírus | Segurança | Verificado |
| Pacote Office | Produtividade | Verificado |
| Sistemas internos | ERP/CRM | Verificado |

---

## 🌐 Diagrama de Redes

O diagrama completo da topologia de rede está disponível na pasta `/redes/`. Ele documenta:

- Endereçamento IP interno
- Segmentação de VLANs (se aplicável)
- Conexões entre dispositivos
- Pontos de acesso à internet e firewall

---

## 🔐 Análise de Segurança

### ✅ Pontos Fortes
- Presença de firewall na rede
- Uso de antivírus nos endpoints
- Separação física entre setores

### ⚠️ Vulnerabilidades Encontradas
- Senhas fracas ou padrão em dispositivos de rede
- Falta de política formal de atualização de software
- Ausência de segmentação adequada de rede (VLANs)
- Backups sem periodicidade definida
- Falta de autenticação multifator (MFA)

---

## 💡 Recomendações

1. **Implementar política de senhas fortes** e troca periódica
2. **Configurar atualizações automáticas** de sistemas e softwares
3. **Segmentar a rede** em VLANs por departamento
4. **Estabelecer rotina de backup** com armazenamento externo
5. **Adotar autenticação multifator (MFA)** para acessos críticos
6. **Realizar auditorias periódicas** de segurança

---

## 🛠️ Ferramentas Utilizadas

- **Draw.io / Lucidchart** — Criação do diagrama de redes
- **Nmap** — Mapeamento de dispositivos na rede
- **Microsoft Excel / Google Sheets** — Inventário de hardware e software
- **Git + GitHub** — Versionamento do projeto

---

## 📚 Referências

- ABNT NBR ISO/IEC 27001 — Gestão de Segurança da Informação
- NIST Cybersecurity Framework
- Material didático da disciplina — Ciência da Computação

---

## 👨‍💻 Autor

**Brenno Robson Ferreira de Araújo**  
Estudante de Ciência da Computação  
[GitHub](https://github.com/Fitib8) | [LinkedIn](https://www.linkedin.com/in/brenno-rf)
