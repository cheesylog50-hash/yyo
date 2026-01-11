# yyo
// Security: Sanitize inputs to prevent XSS
function sanitizeInput(input) {
  return input.replace(/<script[^>]*>.*?<\/script>/gi, '').replace(/<[^>]*>/g, '');
}

// CSRF Token (client-side; in production, generate server-side)
function generateCSRFToken() {
  return Math.random().toString(36).substring(2);
}

// Form Validation and Submission
document.addEventListener('DOMContentLoaded', () => {
  const forms = document.querySelectorAll('form');
  forms.forEach(form => {
    form.addEventListener('submit', (e) => {
      e.preventDefault();
      const inputs = form.querySelectorAll('input, textarea, select');
      let valid = true;
      inputs.forEach(input => {
        input.value = sanitizeInput(input.value); // Sanitize
        if (!input.value.trim()) {
          alert(`${input.name} is required.`);
          valid = false;
        }
      });
      if (valid) {
        // Simulate secure submission (replace with API call)
        const csrfToken = generateCSRFToken();
        console.log('Form data:', new FormData(form), 'CSRF Token:', csrfToken);
        alert('Request submitted securely! (In production, this would send to a secure API.)');
        form.reset();
      }
    });
  });
});
