<template>
  <div class="container my-5 py-5" id="about">
    <div class="row align-items-center g-0 overflow-hidden">
        <div class="text-center" id="mission">
        <h1>About Us</h1>
        <p>Accessible, high-quality education on the palm of your hands.</p>
        </div>
      <div class="col-md-6 bg-light d-flex" style="height: 500px;">
        <iframe 
          src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d387193.305935303!2d-74.25986548248684!3d40.69714941932609!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x89c24fa5d33f083b%3A0xc80b8f06e177fe62!2sNew%20York%2C%20NY%2C%20USA!5e0!3m2!1sen!2s!4v1700000000000" 
          class="w-100 h-100"
          style="border:0;" 
          allowfullscreen="" 
          loading="lazy">
        </iframe>
      </div>

      <div class="col-md-6 p-4 p-lg-5 bg-white" id="contact">
        <div class="mb-4">
          <h2 class="fw-bold">Get in Touch</h2>
          <p class="text-secondary">Have questions? Fill out the form below.</p>
        </div>

        <form>
          <div class="mb-3">
            <label class="form-label small fw-bold">Full Name</label>
            <input type="text" class="form-control" placeholder="John Doe" required />
          </div>

          <div class="mb-3">
            <label class="form-label small fw-bold">Email</label>
            <input type="email" class="form-control" placeholder="email@example.com" required />
          </div>

          <div class="mb-3">
            <label class="form-label small fw-bold">How can we help?</label>
            <textarea class="form-control" rows="4" placeholder="Your message..." required></textarea>
          </div>

          <button type="submit" class="btn btn-primary w-100 py-2 fw-bold">
            Send Message
          </button>
  
        </form>
      </div>
    </div>
  </div>
</template>