FakeMeme.io — Detector de Memes Enganosos

FakeMeme.io é uma ferramenta de análise de memes projetada para identificar imagens manipuladas, alteradas ou potencialmente enganosas.
Ele combina pré-processamento visual, extração de características clássicas, OCR e um modelo de machine learning leve (SVM) para entregar análises rápidas, transparentes e acessíveis.

🚀 Funcionalidades Principais
🔍 Classificação de Memes

O modelo distingue entre:

0 — Real / Não-enganoso (Não-hateful)

1 — Enganoso / Manipulado / Potencialmente enganoso

📊 Relatórios Explicativos em PDF

Para cada imagem enviada, o sistema gera automaticamente um relatório contendo:

Pré-visualização da imagem analisada

Recursos visuais extraídos

Contribuições aproximadas das features

Probabilidades por classe

Interpretação clara da decisão

Download automático do PDF

🧠 Modelo leve e eficiente

Utiliza:

Extração de textura (LBP)

Borda / contornos (Canny)

Estatísticas de cor

Indicadores de compressão JPEG

OCR (texto e confiança)

🧪 Testar agora no Google Colab

🎯 Execute o projeto completo aqui:
👉 https://colab.research.google.com/drive/129L7F0jC5lA8bxYeNWRSqk392Yv12tS1?authuser=0#scrollTo=vgcqynPfLA_X

🗂️ Estrutura do Projeto
/content/features/         # Base de features extraídas
/content/models/           # Modelo SVM treinado
extract_features.py        # Funções de extração
train_model.ipynb          # Treinamento no Colab
analyze_meme.ipynb         # Geração de relatórios
README.md

📥 Como usar (no Colab)

Acesse o link acima.

Execute as células na ordem.

Na célula final, faça upload de uma imagem de meme.

Veja o resultado no próprio notebook.

Baixe o relatório em PDF gerado automaticamente.

📌 Objetivo

O FakeMeme.io facilita a inspeção de memes que circulam em redes sociais, ajudando usuários a identificar sinais de manipulação visual e textual, promovendo transparência e verificação rápida.

🛠 Tecnologias utilizadas

Python 3

Scikit-learn

OpenCV

NumPy / Pandas

Tesseract OCR

Matplotlib

Google Colab

🤝 Contribuições

Sugestões, melhorias e pull requests são sempre bem-vindos.

📄 Licença

Livre para uso, modificação e redistribuição.