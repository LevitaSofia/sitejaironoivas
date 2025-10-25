# 📸 Como Adicionar suas Imagens ao Site

## 📋 Passo a Passo:

### 1️⃣ Salvar as Imagens na Pasta
Salve suas fotos na pasta `imagens/` com estes nomes **EXATOS**:

```
📁 imagens/
├── card-contato.jpg               (Card de contato/logo)
├── vestido-dourado-bordado.jpg    (Vestido dourado com bordados)
├── terno-azul-noivo.jpg           (Terno azul marinho detalhe)
├── terno-azul-completo.jpg        (Terno azul completo com óculos)
├── terno-azul-lateral.jpg         (Terno azul vista lateral)
├── terno-branco-elegante.jpg      (Terno branco frontal)
├── terno-branco-perfil.jpg        (Terno branco de perfil)
├── conjunto-casal-marsala.jpg     (Vestido marsala + terno)
├── vestido-azul-princesa.jpg      (Vestido azul estilo princesa)
└── vestido-rosa-festa.jpg         (Vestido rosa com tiara)
```

### 2️⃣ Ativar no Site
1. Abra o arquivo `index.html` no VS Code
2. Procure por `SITE_CONFIG = {`  
3. Encontre a linha `imagens: [`
4. Descomente (remova as //) das linhas das imagens

### 3️⃣ Código Pronto para Usar
```javascript
imagens: [
  "imagens/vestido-dourado-bordado.jpg",
  "imagens/terno-azul-noivo.jpg", 
  "imagens/terno-azul-completo.jpg",
  "imagens/terno-azul-lateral.jpg",
  "imagens/terno-branco-elegante.jpg",
  "imagens/terno-branco-perfil.jpg",
  "imagens/conjunto-casal-marsala.jpg",
  "imagens/vestido-azul-princesa.jpg", 
  "imagens/vestido-rosa-festa.jpg"
]
```

## ✅ Resultado:
- Galeria com 9 imagens profissionais
- Lightbox para ampliar fotos  
- Layout responsivo automático
- Hover effects nas imagens

## 🔧 Dicas:
- **Formato:** Use JPG ou PNG
- **Tamanho:** Recomendado 800x600px ou similar
- **Qualidade:** Boa resolução mas não muito pesada
- **Nomes:** Use exatamente os nomes listados acima