# CP3 - Java
**Nome:** Riquelme Santos da Mata  
**Turma:** CCPH2
**Curso:** Ciência da Computação
**Github:** r1qk 

## Descrição do Porjeto
Este repositório contém o link para cada uma das atividades realizadas anteriormente. Cada atividade tem seus próprios commits.

Esse projeto representa o resultado do aprendizado das aulas 1-9
da matéria Programação Orientada a Objetos, onde desenvolvemos o sistema FiapRide. Nesse projeto, foi utilizado a classe Cachorro, onde foi aprimorada com o decorrer das atividades.

OBS: O arquivo e/ou imagem do diagrama em ASTAH, documentação estão dentro dos repositórios.

Atividade 1  - Classes e objetos 
https://github.com/r1qk/Atividade_java  
Atividade 2 - Métodos e comportamentos
https://github.com/r1qk/Atividade2_java  
Atividade 3 - Encapsulamento
https://github.com/r1qk/Atividade-3-java  
Atividade 4 - Construtores
https://github.com/r1qk/Atividade-4-Java  
Atividade 5 - Relacionamentos
https://github.com/r1qk/Atividade-5-java  
Atividade 6 - Herança
https://github.com/r1qk/Atividade-6-java  
Atividade 7 - Polimorfismo
https://github.com/r1qk/Atividade-7-java  
Atividade 8 - Classes abstratas
https://github.com/r1qk/Atividade-8-java  
Atividade 9 - Interface
https://github.com/r1qk/Atividade-9-java

## ✅ Checklist de Implementação
- [ x ] Aula 1 - Classes e objetos 
- [ x ] Aula 2 - Métodos e comportamentos
- [ x ] Aula 3 - Encapsulamento
- [ x ] Aula 4 - Construtores
- [ x ] Aula 5 - Relacionamentos
- [ x ] Aula 6 - Herança
- [ x ] Aula 7 - Polimorfismo
- [ x ] Aula 8 - Classes abstratas
- [ x ] Aula 9 - Interface

## 🤔 Perguntas de reflexão 
### Aula 01 - Classes e objetos 
**Pergunta:** Por que precisamos criar uma classe Passageiro? Não seria mais fácil apenas criar variáveis soltas no main, como String nomeAna = "Ana" e double saldoAna = 50.0?  
**Pense:** E se o FiapRide tiver 1 milhão de usuários? Como a Classe ajuda a resolver isso?
**Resposta:** A classe funciona como um molde, armazenando atributos e funções que determinado objeto pode fazer. Ao invés de termos várias variáveis separadas, temos um molde para variáveis da mesma estrutura, evitando reescrever um código novamente.
Tentar gerenciar milhões de variáveis soltas para vários usuários no main é humanamente impossível e tecnicamente inviável. Com a classe você pode criar uma Lista de Passageiros e o código para processar 10 ou 1 milhão de usuários é o mesmo.

### Aula 02 - Métodos e comportamentos

**Pergunta:** Se nós podemos simplesmente fazer passageiro.saldo = passageiro.saldo + 100 diretamente no código principal, por que dá tanto trabalho criar um método específico chamado adicionarSaldo(valor) para fazer isso? Quais seriam os riscos para a nossa startup de mobilidade se deixássemos qualquer programador alterar o saldo diretamente?  
**Resposta:** O uso de adicionarSaldo(valor) não é sobre escrever mais código, é sobre controle e escalabilidade. Tratar o saldo como um dado sagrado e protegido garante que a startup tenha uma base sólida, auditável e fácil de evoluir, evitando prejuízos financeiros e falhas críticas de operação.

### Aula 3 - Encapsulamento
**Pergunta:** No nosso código, os atributos são private, mas os métodos getSaldo() e getNome() são public. Por que é seguro deixar o get público, mas perigoso deixar o atributo original público?  
**Pense bem:** Qual a diferença entre dar a alguém uma CÓPIA de um documento seu, e entregar o documento ORIGINAL para a pessoa rasurar? 
**Resposta:** Porque o *getSaldo()* e o *getNome()* servem apenas para exibir e retornar uma variável, sendo possível exibí-la para o usuário. Já o atributo original não deve ser fornecido para o usuário, para que o usuário ou qualquer outra pessoa não tenha o poder de alterar o atributo original. É como entregar a alguém uma cópia de um documento e o original.

### Aula 4 - Construtores
**Pergunta:** "Na nossa classe Veiculo, nós tomamos duas decisões arquitetônicas muito importantes:
Nós não criamos o método setModelo().
O setPlaca() foi criado como privado, e criamos um método público chamado atualizarPlaca() para acessá-lo.
Pensando no mundo real e no Clean Code: Por que é um erro gravíssimo clicar em 'Gerar Getters e Setters para tudo' automaticamente na sua IDE? Como as nossas duas decisões acima protegem o sistema de fraudes e falhas de lógica?"  
**Dica:** Pense sobre o que pode ou não mudar fisicamente em um carro, e a diferença entre "alterar um dado no banco" e "executar um processo real no Detran".   
**Respostas:** Existem parâmetros que não devem ser alterados, como a marca de um carro. Não faz sentido definir um Set se o parâmetro deve ser imutável.  
Se todos os atributos tivessem funções get, informações importantes poderiam ser exibidas ao público, o que, muitas vezes, é algo inseguro. Quando exportamos um código direto de um diagrama Astah, é muito importante revisar esse código e adaptá-lo, removendo os Getters e os Setters desnecessários.

### Aula 5 - Relacionamentos
**Pergunta:** "No construtor da Viagem, nós exigimos o objeto inteiro (Passageiro solicitante). Se o nosso resumo só precisa imprimir o nome da pessoa, não seria mais fácil e mais leve pedir apenas a String do nome no construtor da Viagem (String nomeDoPassageiro) em vez do objeto todo?"  
**Pense** nas regras de negócio: O que acontece na hora que a Viagem acaba e o sistema precisa descontar o saldo? Se a Viagem tiver apenas a String "Ana Silva", ela consegue mexer no dinheiro dela?  
**Resposta:** Não é melhor usar apenas a String, porque ela guarda só o nome e não permite executar ações. A Viagem precisa do objeto Passageiro para acessar e modificar dados reais, como descontar o saldo ao final. Ou seja, o objeto completo é necessário não só pelos dados, mas pelo comportamento que ele oferece.

### Aula 6 - Herança
**Pergunta:** "No nosso código, a mãe Veiculo possui os atributos placa e modelo como private. Quando o Carro herda de Veiculo, ele recebe esses atributos, mas o código dentro de Carro NÃO consegue fazer this.placa = "ABC". Ele é obrigado a usar o super() ou o setPlaca().  
**Pense:** Por que o Java não deixa a filha alterar as variáveis privadas da mãe diretamente? Qual o princípio das aulas passadas que isso está protegendo?"  
**Resposta:** A classe filha não pode alterar os atributos da classe mãe pois eles foram definidos como privados. Isso nega qualquer alteração, tanto no código principal quanto de classes filhas.

### Aula 7 - Polimorfismo
**Pergunta:** "No nosso loop for (Veiculo veiculo : frota), a variável veiculo é do tipo genérico Veiculo. Se esquecêssemos de criar o método calcularAutonomia() lá na classe mãe Veiculo, nós conseguiríamos chamá-lo dentro do loop, mesmo sabendo que ele existe dentro do Carro e da Moto? Por que o contrato precisa existir na base da hierarquia?"
**Resposta:** Não. O método foi criado na classe mãe (Veiculo) e sobrescrito nas classes filhsa. Se o método não existe na classe mãe, então ele não foi sobrescrito, além de que esse método não existiria na classe mãe.  

### Aula 8 - Classes abstratas
**Pergunta 1:**  "Pense no mundo real: Faz sentido existir um objeto que é APENAS 'Veículo' sem ser um tipo específico? Você já entrou em uma concessionária e comprou "um veículo" genérico, sem ser carro, moto, caminhão ou nada disso?

**Resposta 1:** Não. Veículo é um conceito abstrato que existe para agrupar características comuns — o que existe concretamente são carros, motos, caminhões. No código, a mesma lógica se aplica.

**Pergunta 2:** Por que, então, no código, precisamos EXPLICITAMENTE dizer ao Java que Veiculo é abstract? Por que ele não deduz isso sozinho? 

**Resposta 2:** Porque o Java não conhece suas regras de negócio. Ele enxerga sintaxe, não intenção. O abstract é a forma de comunicar ao compilador — e à sua equipe — que aquela classe existe só como molde.

**Pergunta 3:** "Se esquecermos de colocar abstract, qual o risco que corremos? Alguém pode criar new Veiculo() e quebrar a lógica do nosso sistema?""

**Resposta 3:** Resposta: Sem abstract, new Veiculo() compila normalmente. Você cria um objeto sem significado real, com comportamento genérico ou incompleto, e o sistema não quebra na hora — ele se comporta errado. Bug silencioso, descoberto tarde, no pior momento.

### Aula 9 - Interface
**Pergunta:** "Por que Java permite herança simples (apenas uma mãe), mas múltipla implementação de interfaces (vários contratos)?  
**Pense:** Se CarroEletrico pudesse herdar de Veiculo E de Bateria ao mesmo tempo (herança múltipla), o que aconteceria se AMBAS as mães tivessem um método chamado ligar()? 
Como as interfaces resolvem esse problema?"  
**Resposta:** A herança simples evita o caos estrutural, enquanto a múltipla implementação de interfaces oferece flexibilidade sem os riscos da herança múltipla de estado e comportamento.


