# Monorepo Example with Yarn Workspaces

This project is a simple **monorepo** using **Yarn Workspaces**.  
It contains three workspaces:

1. **@monorepo/utils** – Shared utility functions.
2. **@monorepo/api-server** – Express API that uses the utilities.
3. **@monorepo/web-app** – Frontend web app consuming the API.

---

## 📂 Project Structure

monorepo/
├── package.json # Root package config with Yarn workspaces
├── yarn.lock
├── packages/
│ ├── utils/ # @monorepo/utils package
│ │ ├── package.json
│ │ └── index.js
│ ├── api-server/ # @monorepo/api-server package
│ │ ├── package.json
│ │ └── src/index.js
│ └── web-app/ # @monorepo/web-app package
│ ├── package.json
│ ├── public/
│ └── src/
│ └── App.js


---

## ⚙️ Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/alsfimayo/monorepo.git
   cd monorepo


**Install dependencies**
yarn install


**Running the Application**

**Start the API Server**
yarn start:api
Runs at http://localhost:5000

**Start the Web App**
yarn start:web
Runs at http://localhost:3000
