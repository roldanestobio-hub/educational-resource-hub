<template>

  <div class="container-fluid p-0" id="home">
    
    <div class="bg-light py-5 mb-5 mx-3 border-bottom">
      <div class="container">
        <div class="row">
          <div class="col-12 text-center" id="introduction">
            <h1 class="display-4 fw-semibold">Welcome to LearningHub</h1>
            <p class="lead text-secondary">Where pursuing knowledge is worth the risk.</p>
          </div>
        </div>
      </div>
    </div>

    <div class="container mb-5">
      <div class="row mb-4">
        <div class="col-12" id="featured">
          <h2 class="text-center fw-semibold">Featured Resources</h2>
          <hr class="w-25 mx-auto text-primary">
        </div>
      </div>

      <div class="row g-4 justify-content-center">
        
        <div class="col-12 col-md-6 col-lg-4">
          <div class="card h-100 shadow-sm">
            <img src="../../public/images/comsci.jpg" class="card-img-top" alt="Resource 1">
            <div class="card-body d-flex flex-column">
              <h5 class="card-title">Computer Science basics</h5>
              <p class="card-text text-muted">A comprehensive guide for beginners starting their journey into the world of programming.</p>
              <a href="#" class="btn btn-outline-primary mt-auto">View Resource</a>
            </div>
          </div>
        </div>

        <div class="col-12 col-md-6 col-lg-4">
          <div class="card h-100 shadow-sm">
            <img src="../../public/images/math.jpg" class="card-img-top" alt="Resource 2">
            <div class="card-body d-flex flex-column">
              <h5 class="card-title">Advanced Mathematics</h5>
              <p class="card-text text-muted">Deep dive into calculus and linear algebra with interactive examples and practice sets.</p>
              <a href="#" class="btn btn-outline-primary mt-auto">View Resource</a>
            </div>
          </div>
        </div>

        <div class="col-12 col-md-6 col-lg-4">
          <div class="card h-100 shadow-sm">
            <img src="../../public/images/marketing.jpg" class="card-img-top" alt="Resource 3">
            <div class="card-body d-flex flex-column">
              <h5 class="card-title">Digital Marketing 101</h5>
              <p class="card-text text-muted">Learn how to build a brand and reach your audience using modern digital strategies.</p>
              <a href="#" class="btn btn-outline-primary mt-auto">View Resource</a>
            </div>
          </div>
        </div>

      </div>
    </div>
  </div>
</template>