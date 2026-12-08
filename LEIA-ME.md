# Cofre dos 12 códigos

## Códigos atuais (campos 1 a 12)
1. CAFE12
2. NUVEM7
3. PIPA03
4. RAIO88
5. TREVO5
6. VELA09
7. ONDA42
8. PEDRA1
9. FAROL6
10. MAPA77
11. CHAVE3
12. FIM999

## Trocar o vídeo
Em index.html, altere VIDEO_ID (ex.: youtube.com/watch?v=ABC123 -> "ABC123").

## Trocar os códigos
Gere o hash de cada código no formato  posição:CÓDIGO  (posição começa em 0, código em MAIÚSCULAS):
  python3 -c "import hashlib;print(hashlib.sha256(b'0:CAFE12').hexdigest())"
Cole os 12 hashes no array HASHES do index.html.

## Publicar no Vercel
Opção 1: vercel.com/new -> envie a pasta (ou suba num repositório GitHub e importe). Framework: Other, sem build.
Opção 2: no terminal, dentro da pasta: npx vercel --prod
