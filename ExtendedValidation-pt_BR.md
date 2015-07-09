#ExtendedValidation
##Uma extensão do BeanValidation 1.1

###Flexível, extensível e fácil de usar
Este componente não é uma implementação completa do BeanValidation API 1.1, e sim uma extensão que adiciona funcionalidades a essa, independente da implementação concreta utilizada, e pode facilmente ser integrada a projetos novos ou existentes.

Todas as implementações de elementos da API delegam, ao final de seu incremento à funcionalidade, a conclusão do processamento ao seu par padrão definido pela implementação da API escolhida. Este princípio garante que comportamentos existentes em projetos legados não sejam afetados, minimizando riscos na adoção do componente neste cenário.

Idealizado para facilitar o uso da validação através da BeanValidation API em projetos grandes e complexos, apresentando soluções como: permitir o desacoplamento entre as Constraint das implementações dos ConstraintValidator; possibilita especificar multiplos arquivos de mensagens ou mesmo substituir o uso de arquivos por outra fonte, como por exemplo banco de dados, módulos ou aplicações externas, rotinas mainframe etc.; também disponibiliza um incremento à API para simplificar a atribuição de valores a parâmetros especificados em mensagens na fase de interpolação.