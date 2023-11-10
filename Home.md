## Introduction
This wiki provides documentation for the collaborative workspace API. The API uses Ruby on Rails and PostgreSQL for the framework and database respectively.

## Authentication
The API uses Rails' default session cookies to authenticate users, and all requests that require authentication must include these cookies. For JavaScript, the way to do this is by including `credentials: include` as a fetch request header.

Example:

    fetch(`http://localhost:3000/boards`, {
        credentials: 'include',
        method: 'post',
        body: formData
    }).then(response => response.json())
      .then(json => ...);
