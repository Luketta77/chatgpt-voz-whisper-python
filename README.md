# 🎙️ Conversando por Voz com ChatGPT usando Whisper e Python

Este projeto demonstra como criar um sistema simples de **conversa por voz com inteligência artificial** utilizando:

- OpenAI Whisper (Speech-to-Text)
- ChatGPT (Processamento de linguagem)
- Google Text-to-Speech (gTTS)
- Python

A aplicação permite que o usuário **fale uma pergunta**, o sistema **transcreva a fala para texto**, envie ao **ChatGPT** e depois **responda em áudio**.

---

# 🚀 Tecnologias utilizadas

- Python
- OpenAI API
- Whisper
- Google Text-to-Speech (gTTS)
- PyAudio
- SpeechRecognition

---

# 🧠 Como funciona

Fluxo da aplicação:

1️⃣ Usuário fala no microfone  
2️⃣ Whisper converte **voz → texto**  
3️⃣ O texto é enviado para o **ChatGPT**  
4️⃣ O ChatGPT gera uma resposta  
5️⃣ gTTS converte **texto → voz**  
6️⃣ O sistema reproduz a resposta em áudio

---

# 📦 Instalação

Clone o repositório:

```bash
git clone https://github.com/seuusuario/chatgpt-voz-whisper-python

Entre na pasta:

cd chatgpt-voz-whisper-python

Instale as dependências:

pip install openai gtts SpeechRecognition pyaudio
🔑 Configuração da API

Crie uma variável de ambiente com sua chave da OpenAI:

Linux/Mac:

export OPENAI_API_KEY="sua_chave"

Windows:

setx OPENAI_API_KEY "sua_chave"
💻 Código principal
import openai
import speech_recognition as sr
from gtts import gTTS
import os

recognizer = sr.Recognizer()

with sr.Microphone() as source:
    print("Fale alguma coisa...")
    audio = recognizer.listen(source)

try:
    texto = recognizer.recognize_google(audio, language="pt-BR")
    print("Você disse:", texto)

    resposta = openai.ChatCompletion.create(
        model="gpt-3.5-turbo",
        messages=[{"role": "user", "content": texto}]
    )

    resposta_texto = resposta['choices'][0]['message']['content']
    print("ChatGPT:", resposta_texto)

    tts = gTTS(resposta_texto, lang='pt')
    tts.save("resposta.mp3")

    os.system("start resposta.mp3")

except Exception as e:
    print("Erro:", e)
🎯 Possíveis melhorias

Interface gráfica

Histórico de conversa

Suporte multi-idiomas

Assistente virtual

Integração com automação residencial

📚 Referências

Artigo da DIO:

https://web.dio.me/articles/conversando-por-voz-com-o-chatgpt-utilizando-whisper-openai-e-python

Lab original:

https://bit.ly/41XfKaM

👨‍💻 Autor

Projeto desenvolvido por Lucas Ferreira como parte do desafio da DIO - Digital Innovation One.
