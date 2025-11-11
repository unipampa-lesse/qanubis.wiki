# Contribution Guidelines
Thank you for considering contributing to QAnubis! To ensure a smooth and efficient collaboration, please follow these guidelines when submitting contributions.

## How to Contribute
1. **Clone the Repository**: Start by cloning the QAnubis repository to your local machine.
    ```bash
    git clone https://github.com/unipampa-lesse/qanubis.git
    ```
2. **Create a Branch**: Create a new branch for your contribution.
    ```bash
    git checkout -b feat/{issue-number}
    ```
3. **Make Changes**: Implement your changes, whether they are bug fixes, new features, or documentation improvements.
4. **Commit Changes**: Commit your changes with a clear and descriptive message. Using conventional commit messages is encouraged.
    ```bash
    git commit -m "feat: Add feature description"
    ```
5. **Push Changes**: Push your changes to your forked repository.
    ```bash
    git push origin feat/{issue-number}
    ``` 
6. **Create a Pull Request**: Open a pull request against the `main` branch of the QAnubis repository. Provide a detailed description of your changes and reference any related issues.

## Branches 
- Use feature branches named `feat/{issue-number}` for new features.
- Use bugfix branches named `fix/{issue-number}` for bug fixes.

## Commit Messages
- Use clear and concise commit messages.
- Follow the conventional commit format: `type: description` (e.g., `feat: Add user login feature`).
- Conventional types include `feat`, `fix`, `docs`, `style`, `refactor`, `test`, and `chore`.

## Review Process
All contributions will be reviewed by the maintainers. You may be asked to make changes or provide additional information. Please be patient and responsive during this process.

## License
By contributing to QAnubis, you agree that your contributions will be licensed under the same license as the project (MIT License).
Thank you for helping to improve QAnubis!

## Run Locally
To run QAnubis locally for development or testing purposes, follow these steps:
### Prerequisites
1. **Install PNPM**: If you haven't already, install [PNPM](https://pnpm.io/) globally:
    ```bash
    npm install -g pnpm
    ```
2. Docker is required to run QAnubis locally. Make sure you have [Docker](https://www.docker.com/get-started) installed and running on your machine.

### Steps to Run Locally
1. **Clone the Repository**: Start by cloning the QAnubis repository to your local machine.
    ```bash
    git clone https://github.com/unipampa-lesse/qanubis.git
    ```
2. **Navigate to the Project Directory**:
    ```bash
    cd qanubis
    ```
3. Run docker compose to start the required services:
    ```bash
    docker compose up -d
    ```
4. **Install Dependencies**: Make sure you have all the necessary dependencies installed. You can do this by running:
    ```bash
    pnpm install
    ```
5. **Start the Development Server**: Once the dependencies are installed, you can start the development server with:
    ```bash
    pnpm start:dev
    ```
6. **Access the Application**: Open your web browser and navigate to `http://localhost:3000` to access the QAnubis application.
