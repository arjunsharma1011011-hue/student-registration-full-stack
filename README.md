<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Library Manager (JavaScript)</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f4f4;
      padding: 20px;
    }
    .container {
      max-width: 600px;
      margin: auto;
      background: white;
      padding: 20px;
      border-radius: 12px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }
    .book {
      padding: 10px;
      background: #fafafa;
      border: 1px solid #ddd;
      border-radius: 10px;
      margin: 10px 0;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    input, button {
      padding: 10px;
      margin: 5px 0;
      border-radius: 8px;
      border: 1px solid #ccc;
      width: 100%;
    }
    button {
      background: black;
      color: white;
      cursor: pointer;
    }
    button:hover {
      opacity: 0.8;
    }
  </style>
</head>

<body>

  <div class="container">
    <h1 style="text-align:center;">📚 Library Manager</h1>

    <!-- Search bar -->
    <input id="searchInput" type="text" placeholder="Search books..." />

    <!-- Add book -->
    <input id="titleInput" type="text" placeholder="Book Title" />
    <input id="authorInput" type="text" placeholder="Author" />
    <button onclick="addBook()">Add Book</button>

    <h2>Book List</h2>
    <div id="bookList"></div>
  </div>

  <script>
    let books = [
      { id: 1, title: "The Alchemist", author: "Paulo Coelho" },
      { id: 2, title: "Atomic Habits", author: "James Clear" }
    ];

    function renderBooks() {
      const list = document.getElementById("bookList");
      const search = document.getElementById("searchInput").value.toLowerCase();

      list.innerHTML = "";

      const filtered = books.filter(b =>
        b.title.toLowerCase().includes(search) ||
        b.author.toLowerCase().includes(search)
      );

      if (filtered.length === 0) {
        list.innerHTML = "<p>No books found</p>";
        return;
      }

      filtered.forEach(book => {
        const div = document.createElement("div");
        div.className = "book";

        div.innerHTML = `
          <div>
            <strong>${book.title}</strong><br>
            <small>${book.author}</small>
          </div>
          <button onclick="removeBook(${book.id})" style="background:red;">Remove</button>
        `;

        list.appendChild(div);
      });
    }

    function addBook() {
      const title = document.getElementById("titleInput").value.trim();
      const author = document.getElementById("authorInput").value.trim();

      if (!title || !author) {
        alert("Please fill both fields");
        return;
      }

      const newBook = {
        id: Date.now(),
        title: title,
        author: author
      };

      books.push(newBook);

      document.getElementById("titleInput").value = "";
      document.getElementById("authorInput").value = "";

      renderBooks();
    }

    function removeBook(id) {
      books = books.filter(book => book.id !== id);
      renderBooks();
    }

    document.getElementById("searchInput").addEventListener("input", renderBooks);

    renderBooks();
  </script>

</body>
</html>
