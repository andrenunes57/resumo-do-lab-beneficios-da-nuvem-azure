# Resumo do curso da DIO - Benefícios da Nuvem Azure

Este repositório contém um resumo dos tópicos aprendidos no módulo Benefícios da Nuvem Microsoft Azure da Digital Innovation One.

## Tópicos aprendidos
 - Alta Disponibilidade: Refere-se à porcentagem de tempo em que o serviço ficará disponível. Existem serviços na Azure em que a disponibilidade é garantida pela própria Azure, e outros casos em que a disponibilidade dependerá de como a configuração do recurso é feita. A porcentagem é dada inicialmente por 99% e pode aumentar, por exemplo, para 99,99%. Quanto mais próximo de 100%, maior a disponibilidade e maior o custo do recurso para alcançar essa disponibilidade. Essa escolha vai depender de quando um serviço precisa estar em funcionamento (uptime).
     - Para mais detalhes das porcentagens de Alta Disponibilidade, veja a imagem abaixo:
     [Azure Service Level Objective SLO](images/azure-service-level-objective-slo.png)
 - Escalabilidade: Refere-se ao aumento de recursos para atender a uma demanda maior. Divide-se em duas categorias:
     - Escalabilidade (escalar verticalmente) - Significa aumentar o poder de processamento e armazenamento de uma máquina que já está em uso.
     - Elasticidade (escalar horizontalmente) - Significa criar redundâncias (cópias do mesmo servidor) para atender a uma demanda inesperada ou difícil de mensurar com precisão, como, por exemplo, a Black Friday para e-commerces, onde se espera um aumento da demanda pelo serviço, mas não se sabe exatamente quanto.
 - Confiabilidade: Possibilidade de criar recursos em diferentes lugares (geograficamente falando), para evitar algum determinado ocorrido que possa atingir uma localidade, como um furacão que pode atingir uma região, mas posso ter o servidor em outra localidade onde não ocorreu o desastre natural.
 - Previsibilidade: Casos de sucesso de implementação de nuvem por outras empresas, dando assim um respaldo para novas empresas adotarem esses serviços.
 - Segurança: A Azure oferece serviços de segurança que o usuário deve configurar para garantir a confiança no serviço.
 - Governança: A Azure oferece meios para empresas estarem em conformidade com processos de auditoria.
 - Gerenciabilidade: Na ótica do desenvolvedor(a) que irá criar os recursos, a Azure oferece diversos meios para a criação dos mesmos, tanto algo mais "user-friendly" como o portal web, quanto algo mais automatizado como a configuração de um arquivo de criação automatizada.
 