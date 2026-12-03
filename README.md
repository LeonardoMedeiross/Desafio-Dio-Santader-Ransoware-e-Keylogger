# 🛡️ Simulando um Malware de Captura de Dados Simples em Python e Aprendendo a se Proteger

Projeto desenvolvido para o desafio da [DIO](https://www.dio.me/) **"Simulando um Malware de Captura de Dados Simples em Python e Aprendendo a se Proteger"**.

> ⚠️ **Aviso legal e ético:** todo o conteúdo deste repositório tem **fins exclusivamente educacionais**. Os scripts foram executados apenas em **ambiente controlado e isolado** (máquina virtual própria), com arquivos de teste criados por mim. Não utilize este material contra sistemas, redes ou pessoas sem autorização expressa. O autor não se responsabiliza por uso indevido.

---

## 📖 Entendendo o Desafio

Chegou a hora de colocar em prática todo o conhecimento absorvido ao longo das aulas. O projeto é uma oportunidade de experimentar, compreender e documentar o funcionamento de **malwares simulados com Python**, em um ambiente **100% controlado** e com fins educacionais.

A ideia é implementar (ou registrar em detalhes) os exemplos apresentados no curso: **Ransomware** e **Keylogger**. Esses exercícios mostram, na prática, como essas ameaças digitais funcionam, como capturam ou sequestram dados e, principalmente, como podemos **detectar, mitigar e nos proteger** delas no mundo real.

## 🎯 Descrição do Desafio

Implementar, documentar e compartilhar um projeto prático utilizando **Python**, simulando o comportamento de malwares em um ambiente seguro:

- **Ransomware Simulado:** criar arquivos de teste, implementar um script que criptografa e descriptografa, além de gerar uma mensagem de "resgate".
- **Keylogger Simulado:** programar a captura de teclas em arquivo `.txt`, torná-lo mais furtivo e implementar envio automático por e-mail.
- **Reflexão sobre Defesa:** documentar medidas de prevenção e defesa (antivírus, firewall, sandboxing, conscientização do usuário).

> O desafio é flexível: é possível implementar os exemplos completos (Ransomware + Keylogger) ou apenas documentar em detalhes os estudos, reflexões e aprendizados, além de adaptar os códigos, criar novos cenários ou melhorar as soluções. O mais importante é demonstrar o entendimento e compartilhar a jornada de aprendizado.

## 📚 Objetivos de Aprendizagem

Ao concluir este desafio, você será capaz de:

- Compreender o funcionamento prático de **Ransomware** e **Keylogger**
- Identificar como esses malwares exploram vulnerabilidades e brechas humanas
- Programar scripts simples em **Python** simulando ataques reais em ambiente controlado
- Refletir sobre estratégias de defesa e prevenção contra malwares
- Documentar experimentos e utilizar o **GitHub** como portfólio técnico

## 📦 Entrega do Desafio

1. **Assistir todas as aulas** do curso.
2. **Criar um repositório público no GitHub** contendo:
   - Um arquivo `README.md` detalhado (este arquivo)
   - Scripts e arquivos criados durante os testes

---


## 📁 Estrutura do Repositório

```
.
├── README.md
├── ransomware/
│   ├── ransomware.py
│   ├── descriptografar.py
│   └── arquivos_teste/
├── keylogger/
│   └── keylogger.py
└── docs/
    └── defesa.md
```

_(Ajuste conforme os arquivos que você realmente criou.)_

## ⚙️ Como Executar (somente em ambiente controlado)

```bash
# 1. Clone o repositório
git clone https://github.com/LeonardoMedeiross/<nome-do-repositorio>.git
cd <nome-do-repositorio>

# 2. Crie um ambiente virtual e instale as dependências
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## 🔐 Parte 1: Ransomware Simulado

**O que faz:** cria arquivos de teste, criptografa o conteúdo, gera uma mensagem de "resgate" e permite a descriptografia com a chave gerada.

**Etapas do experimento:**

1. Criação dos arquivos de teste
2. Geração da chave de criptografia
3. Execução do script e criptografia dos arquivos
4. Exibição da mensagem de resgate
5. Descriptografia dos arquivos com a chave

_Descreva aqui o que você observou, com prints dos arquivos antes e depois._

## ⌨️ Parte 2: Keylogger Simulado

**O que faz:** captura as teclas digitadas e registra em um arquivo `.txt`.

**Etapas do experimento:**

1. Captura de teclas e gravação em arquivo
2. Execução em segundo plano (modo mais furtivo)
3. Envio automático dos dados capturados por e-mail (somente com conta de teste)

_Descreva aqui o que você observou, com prints._

## 🛡️ Parte 3: Reflexão sobre Defesa e Mitigação

| Ameaça | Como se proteger |
|--------|------------------|
| Ransomware | Backups offline e frequentes, antivírus/EDR, atualizações em dia, segmentação de rede, princípio do menor privilégio |
| Keylogger | Antivírus/EDR, monitoramento de processos suspeitos, autenticação multifator, teclado virtual em casos sensíveis |
| Envio de dados para fora | Firewall com regras de saída, monitoramento de tráfego (ex.: Wireshark, SIEM) |
| Execução de código suspeito | Sandboxing, restrição de execução de scripts |
| Fator humano | Conscientização do usuário, atenção a phishing e anexos desconhecidos |

_Complemente com as suas próprias reflexões._

## 🧠 Aprendizados

- _O que você aprendeu sobre o funcionamento desses malwares?_
- _Quais indícios de comprometimento (IoCs) você identificou?_
- _Como isso se conecta com detecção e resposta (Blue Team / SOC)?_

## 🔗 Referências

- [DIO: Simulando um Malware de Captura de Dados Simples em Python](https://web.dio.me/lab/simulando-um-malware-de-captura-de-dados-simples-em-python-e-aprendendo-a-se-proteger/learning/dd3f8a01-98f9-48c9-9fc9-a68c23ae4bd5)
- [Documentação do Python](https://docs.python.org/3/)

## 👤 Autor

**Leonardo da Costa Medeiros Camargo**
GitHub: [LeonardoMedeiross](https://github.com/LeonardoMedeiross)