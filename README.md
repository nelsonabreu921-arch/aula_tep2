# Gustavo Diniz Silva
appsleepquality
# 😴 Sleep Quality App

> Aplicativo web que identifica e analisa a **qualidade do sono** da pessoa com base em dados inseridos pelo usuário.

---

## 📋 Sobre o Projeto

O **Sleep Quality App** é uma aplicação web que permite ao usuário registrar seus hábitos de sono e receber uma análise detalhada sobre a qualidade do seu descanso. O sistema avalia fatores como duração, horários, interrupções e sensação ao acordar.

---

## ✨ Funcionalidades

- [x] Registro diário de sono (horário de dormir e acordar)
- [x] Cálculo automático de horas dormidas
- [x] Classificação da qualidade do sono (Ruim / Regular / Boa / Excelente)
- [x] Histórico semanal de sono
- [x] Gráfico de evolução do sono
- [x] Dicas personalizadas para melhorar o sono
- [ ] Notificações de lembrete para dormir
- [ ] Integração com APIs de saúde

---

## 🗂 Estrutura de Pastas

```
sleep_quality_app/
├── index.html                  ← Página principal (dashboard)
├── .gitignore
├── README.md
├── src/
│   ├── css/
│   │   ├── style.css           ← Estilos globais
│   │   └── dashboard.css       ← Estilos do dashboard
│   ├── js/
│   │   ├── main.js             ← Lógica principal
│   │   ├── sleep-calculator.js ← Cálculo e análise do sono
│   │   ├── chart.js            ← Gráficos de evolução
│   │   └── storage.js          ← Salvar dados no LocalStorage
│   └── assets/
│       └── images/             ← Ícones e imagens
├── pages/
│   ├── registro.html           ← Formulário de registro do sono
│   ├── historico.html          ← Histórico semanal
│   └── dicas.html              ← Dicas de qualidade de sono
└── components/
    ├── navbar.html             ← Barra de navegação
    └── card-sono.html          ← Card de resultado do sono
```

---

## 🧠 Como Funciona a Análise do Sono

| Horas Dormidas | Classificação   | Pontuação |
|----------------|-----------------|-----------|
| Menos de 5h    | 😴 Ruim         | 0–25      |
| 5h – 6h        | 😐 Regular      | 26–50     |
| 6h – 8h        | 🙂 Boa          | 51–75     |
| 8h ou mais     | 😁 Excelente    | 76–100    |

> A pontuação também leva em conta **horário de dormir**, **interrupções** e **sensação ao acordar**.

---

## 🚀 Como Rodar o Projeto

1. Clone o repositório:
```bash
git clone https://github.com/nelsonabreu921-arch/sleep_quality_app.git
```

2. Entre na pasta:
```bash
cd sleep_quality_app
```

3. Abra o `index.html` no navegador ou use o **Live Server** no VS Code.

---

## 🛠 Tecnologias Utilizadas

- HTML5
- CSS3
- JavaScript (Vanilla)
- LocalStorage (para salvar os dados)
- Chart.js (para os gráficos)

---

## 📸 Screenshots

> *(Em breve — adicionar prints do app aqui)*

---

## 👤 Autor

**Nelson Abreu**  
GitHub: [@nelsonabreu921-arch](https://github.com/nelsonabreu921-arch)

---

## 📄 Licença

Este projeto está sob a licença MIT.
