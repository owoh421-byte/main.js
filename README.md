document.addEventListener('DOMContentLoaded', function () {
  const form = document.getElementById('contact-form');
  const result = document.getElementById('form-result');

  if (form) {
    form.addEventListener('submit', function (e) {
      e.preventDefault();
      // Simulação simples de envio (substitua por fetch se tiver backend)
      const data = {
        name: form.name.value,
        email: form.email.value,
        message: form.message.value
      };
      // Aqui só mostramos mensagem de sucesso:
      result.textContent = `Obrigado, ${data.name}! Mensagem recebida. (Isso é só um demo.)`;
      form.reset();
    });
  }

  // Exemplo: adicionar comportamento extra se quiser
  console.log('Site pronto — DOM carregado');
});
