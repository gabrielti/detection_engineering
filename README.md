# Detection Engineering Lab
Laboratório independente de estudo e experimentação em Detection Engineering, voltado ao desenvolvimento, implementação e validação de regras de detecção baseadas em comportamentos associados a ameaças cibernéticas. O projeto explora o ciclo de detecção na prática, integrando emulação de ameaças, geração e análise de telemetria, investigação de eventos e desenvolvimento de mecanismos de detecção, utilizando Elastic Stack e ferramentas de monitoramento de rede. A implementação foi conduzida por meio de experimentação prática, combinando documentação técnica, materiais de estudo e pesquisas assistidas por IA para apoiar decisões de arquitetura, configuração da infraestrutura, resolução de problemas e aprofundamento técnico.

Video: https://www.youtube.com/watch?v=4VehvSFT-vw&list=PLLziSifWfUEg

<img width="1536" height="1024" alt="topology_anonimizada" src="https://github.com/user-attachments/assets/42af8673-3cf5-40e4-97cd-4d3b06d09d89" />

**Projeto independente de estudo • Versão pública anonimizada**

## Objetivos
- Desenvolver regras de detecção baseadas em comportamentos observáveis.
- Analisar telemetria de endpoints e redes para identificar atividades suspeitas.
- Compreender a relação entre execução de técnicas ofensivas e geração de eventos.
- Investigar campos, eventos e fontes de dados relevantes para cada cenário.
- Validar regras por meio da reprodução controlada de atividades.
- Identificar limitações, falsos positivos e oportunidades de melhoria nas detecções.

## Ambiente e tecnologias
| Tecnologia | Finalidade |
|---|---|
| Elastic Stack | Ingestão, armazenamento, pesquisa e análise de eventos |
| Kibana | Investigação de eventos e desenvolvimento de regras |
| Filebeat | Coleta e encaminhamento de logs |
| Zeek | Monitoramento e análise de tráfego de rede |
| OPNsense | Firewall e segmentação de rede |
| Sysmon | Geração de telemetria de atividades no Windows |
| Debian | Infraestrutura de monitoramento e suporte ao laboratório |
| Windows | Ambiente de testes e emulação de atividades |

## Metodologia
As detecções são desenvolvidas seguindo um fluxo de experimentação e validação:
1. **Threat Emulation:** reprodução controlada de comportamentos e técnicas associados a ameaças cibernéticas.
2. **Telemetry Generation:** identificação dos eventos produzidos durante a execução das atividades.
3. **Telemetry Analysis:** análise dos logs brutos, campos normalizados e informações relevantes para investigação.
4. **Detection Development:** construção de consultas e regras de detecção com base nos comportamentos observados.
5. **Detection Validation:** execução dos cenários novamente para verificar se as regras identificam as atividades esperadas.
6. **Documentation:** registro da lógica de detecção, evidências, limitações e possíveis melhorias.

https://github.com/user-attachments/assets/aa0cfadd-a59e-4c1f-9259-f8558e4b300b

## Estrutura das detecções
Cada detecção possui documentação técnica, contemplando, conforme aplicável:
- **Detection Name:** identificação da regra.
- **Description:** comportamento que a regra pretende identificar.
- **Detection Logic:** consulta utilizada para identificar a atividade.
- **Telemetry Source:** fonte de dados e eventos utilizados.
- **MITRE ATT&CK:** mapeamento das técnicas relacionadas.
- **Validation:** evidências e resultados dos testes.
- **Limitations:** limitações conhecidas e possíveis falsos positivos.

## Fontes de telemetria
O laboratório utiliza diferentes fontes de eventos para observar atividades em camadas distintas da infraestrutura:
- **Endpoint Telemetry:** processos, arquivos, execução de comandos e atividades do sistema operacional.
- **Network Telemetry:** conexões, protocolos, comunicação entre hosts e comportamentos observados pelo Zeek.
- **Firewall Telemetry:** eventos de tráfego e informações relacionadas ao controle de comunicação entre redes.

A correlação entre essas fontes permite investigar atividades sob diferentes perspectivas, reduzindo a dependência de um único evento ou indicador.

## Escopo e limitações
Este repositório documenta experimentos realizados em ambiente controlado e isolado.
As regras são desenvolvidas e validadas considerando as fontes de telemetria disponíveis no laboratório. Portanto, sua eficácia pode variar conforme a infraestrutura, as configurações dos agentes, as versões das ferramentas e a disponibilidade dos campos utilizados.
As implementações não representam, necessariamente, detecções prontas para ambientes de produção.
Informações de infraestrutura, endereçamento, identificadores e demais detalhes sensíveis foram omitidos ou anonimizados na documentação pública.

## Referências
- [MITRE ATT&CK](https://attack.mitre.org/)
- [Elastic Security](https://www.elastic.co/security)
- [Zeek Documentation](https://docs.zeek.org/)
- [Sysmon Documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)

## Licença
Este projeto possui caráter exclusivamente educacional e independente. As arquiteturas, metodologias e cenários apresentados não representam processos internos, infraestrutura ou informações confidenciais de qualquer organização.
Projeto está licenciado sob a [MIT License](LICENSE), respeitando os direitos autorais e as licenças dos componentes e materiais de terceiros utilizados como referência.
