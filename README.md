<a name="readme-top"></a>

<div align="center">
  <h1 align="center">Evalunia</h1>
  <p align="center">
    Find and review professors, with an AI assistant that has read the reviews
    <br />
    <br />
    <a href="#features">Features</a>
    ·
    <a href="#how-the-assistant-works">How the assistant works</a>
    ·
    <a href="#getting-started">Getting Started</a>
  </p>
</div>

## About The Project

Evalunia is a web app for rating professors. Students can search for professors, read and write reviews, and ask an AI assistant questions like "who is good at explaining algorithms?". The assistant answers from the reviews and links to the professors it mentions.

### Features

* **AI assistant** that searches the professors and their reviews before it answers
* **Add a professor from a link**: paste the address of their page and AI fills in the details
* **Reviews and ratings**, one for each student and professor
* **Search**, with highlights
* **Dashboard** to manage the professors you added
* **Light and dark themes**

### Built With

![Next.js](https://img.shields.io/badge/Next.js%2014-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

It also uses [Clerk](https://clerk.com/) for sign-in, [Pinecone](https://www.pinecone.io/) for vector search, and Llama 3.1 70B through [Together AI](https://www.together.ai/).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## How the assistant works

```mermaid
flowchart LR
    R[Profiles and reviews] --> E1[Embeddings] --> P[(Pinecone)]
    Q[Question] --> S[Llama 3.1] -- search --> P
    P -- best matches --> A[Llama 3.1] --> W[Answer with professors]
```

1. When someone adds a professor or a review, the text is split into small parts, turned into embeddings and stored in Pinecone.
2. When you ask a question, the model first decides what to search for.
3. The closest professors and reviews are given to the model, which writes the answer.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Getting Started

You need Node.js 18 or newer, and accounts for MongoDB, Clerk, Pinecone, Hugging Face and Together AI.

1. Clone the repository and install the packages:

    ```sh
    git clone https://github.com/AbdoWise-z/Evalunia.git
    cd Evalunia
    npm install
    ```

2. Create a `.env` file:

    ```env
    DATABASE_URL=your MongoDB connection string
    NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your Clerk publishable key
    CLERK_SECRET_KEY=your Clerk secret key
    PINECONE_API_KEY=your Pinecone key
    HF_TOKEN=your Hugging Face token, for the embeddings
    TOGETHER_API_KEY=your Together AI key
    GEMINI_API_KEY=your Gemini key, for the older Gemini version of the assistant
    ```

3. In Pinecone, create an index named `prof-review-data` with 1024 dimensions.

4. Create the database collections and start the app:

    ```sh
    npx prisma db push
    npm run dev
    ```

Then open [http://localhost:3000](http://localhost:3000). `scripts/data-pre-loader` has a notebook that loads sample professors.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contributors

This project was developed by
<table>
<tr>

<td align="center">
<a href="https://github.com/AbdoWise-z" target="_blank">
<img src="https://avatars.githubusercontent.com/u/82497296?v=4" width="150px;" alt="Avatar" style="border-radius: 50%;"/><br /><sub><b>Abdelrahman Mahmoud</b></sub><br/></a>
</td>

<td align="center">
<a href="https://github.com/shatha200" target="_blank">
<img src="https://avatars.githubusercontent.com/u/135634123?v=4" width="150px;" alt="Avatar" style="border-radius: 50%;"/><br /><sub><b>shatha200</b></sub><br/></a>
</td>

<td align="center">
<a href="https://github.com/Aryan-Bhargav8" target="_blank">
<img src="https://avatars.githubusercontent.com/u/108352122?v=4" width="150px;" alt="Avatar" style="border-radius: 50%;"/><br /><sub><b>Aryan Bhargav</b></sub><br/></a>
</td>

<td align="center">
<a href="https://github.com/hibahdesu" target="_blank">
<img src="https://avatars.githubusercontent.com/u/92212557?v=4" width="150px;" alt="Avatar" style="border-radius: 50%;"/><br /><sub><b>Hibah Sindi</b></sub><br/></a>
</td>

</tr>
</table>

<p align="right">(<a href="#readme-top">back to top</a>)</p>
