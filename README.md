# 💧 AcquaCEG

Sistema de monitoramento da qualidade da água desenvolvido com Arduino e PlatformIO.

O projeto coleta dados de sensores e os exibe em um display, permitindo acompanhar parâmetros importantes da água em tempo real.

Também sistemas de alarme para casos do tipo se a agua estiver muito baixa, alta, se a condutividade estiver muito alta e etc.

## Objetivo

O AcquaCEG foi criado como um projeto de estudos em Desenvolvimento de Sistemas, com foco em automação, Internet das Coisas (IoT) e monitoramento de sistemas de tratamento de água.

No futuro, a ideia é expandir o projeto para aplicações em sistemas hospitalares, clínicas e laboratórios.

## Funcionalidades

- Monitoramento de temperatura
- Monitoramento da condutividade elétrica
- Monitoramento do nível da água
- Atualização em tempo real

## Tecnologias utilizadas

- Arduino UNO
- C++ (Arduino)
- VS Code
- PlatformIO
- Git
- GitHub

## Hardware

Sensores utilizados:

- Sensor de temperatura DS18B20
- Sensor de condutividade
- Sensor de nível de água
- Display LCD/OLED (opcional)

## Estrutura do projeto

```
AcquaCEG/
│
├── src/        # Arquivos .CPP
├── include/       # Arquivos .h
├── lib/README.md   # Informações adicionais
└── Restante são informações do Platform IO
```

## Como executar

1. Clone o repositório

```bash
git clone https://github.com/seuusuario/AcquaCEG.git
```

2. Abra o projeto do Arduino no PlatformIO.

3. Faça o upload para a placa.

4. Execute o programa dando upload.

## Melhorias futuras

- Histórico de medições
- Medição de pH
- Banco de dados
- Dashboard Web
- ESP32 com Wi-Fi
- Envio de alertas
- Aplicativo mobile
- Calibração automática dos sensores

## Status

🚧 Em desenvolvimento

Versão atual: 1.1

## Autor

Éder Carlos Guimarães

Estudante de Desenvolvimento de Sistemas (ETEC)

## Licença

Este projeto está licenciado sob a licença MIT.
