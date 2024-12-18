// Script JavaScript para o site de acervo digital.

document.addEventListener("DOMContentLoaded", () => {
    const iframe = document.getElementById('googleForm');

    iframe.addEventListener('load', () => {
        const iframeDocument = iframe.contentDocument || iframe.contentWindow.document;

        const resizeObserver = new ResizeObserver(() => {
            iframe.style.height = iframeDocument.body.scrollHeight + 'px';
        });

        resizeObserver.observe(iframeDocument.body);
    });
});
```

---

## Como Usar
### Passos para Configuração

1. **Clone o repositório**:
    ```bash
    git clone https://github.com/seu-usuario/acervo-digital.git
    ```

2. **Abra o arquivo `index.html`** no seu navegador para visualizar o site.

3. **Personalize** os arquivos conforme necessário para atender às suas necessidades.

---