# Giro - Continuidade do Projeto

## Estado verificado

O repositório ainda não possui a aplicação implementada. O estado atual é de estruturação de produto e backlog. Por isso, nenhuma história foi marcada como concluída sem evidência técnica.

## Backlog já existente

- #1 ÉPICO - Acesso e segurança da conta
- #2 US-01 - Criar uma conta na Giro
- #3 US-02 - Entrar na minha conta
- #4 US-03 - Solicitar recuperação de senha
- #5 US-04 - Redefinir minha senha
- #6 US-05 - Encerrar sessão com segurança

## Continuidade adicionada

- #7 ÉPICO - Planejamento financeiro e Salário Seguro
- #8 US-06 - Configurar meu planejamento financeiro
- #9 US-07 - Registrar e manter minhas receitas
- #10 US-08 - Registrar e manter minhas despesas e compromissos
- #11 US-09 - Consultar meu Salário Seguro
- #12 US-10 - Visualizar minha projeção financeira
- #13 US-11 - Simular o impacto de uma nova despesa
- #14 US-12 - Acompanhar minha reserva financeira

## Proposta de valor do MVP

A Giro é uma plataforma de planejamento financeiro para profissionais com renda variável. O núcleo do produto é transformar receitas irregulares, despesas, compromissos e reserva em uma referência simples de disponibilidade financeira para o período.

O Salário Seguro é uma estimativa de planejamento, não uma garantia financeira e não corresponde simplesmente ao saldo do usuário.

### Regra inicial

Disponibilidade estimada = receitas consideradas - despesas e compromissos - valor destinado à reserva.

A primeira implementação deve manter o cálculo determinístico e explicável. Open Finance, custódia de dinheiro, crédito, investimentos, seguros e modelos preditivos ficam fora do MVP inicial.

## Ordem recomendada de implementação

1. Cadastro e login.
2. Configuração do planejamento.
3. Registro de receitas.
4. Registro de despesas e compromissos.
5. Cálculo e visualização do Salário Seguro.
6. Projeção financeira.
7. Simulação de nova despesa.
8. Acompanhamento de reserva.
9. Recuperação de senha, redefinição e logout.
10. Testes dos critérios de aceite prioritários.
