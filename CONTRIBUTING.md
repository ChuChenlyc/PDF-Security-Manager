# Contributing to PDF Security Manager

Thank you for your interest in contributing! This document explains how to set up the project and submit changes.

## Getting Started

1. Fork the repository and clone your fork:
   ```bash
   git clone https://github.com/<your-username>/PDF-Security-Manager.git
   cd PDF-Security-Manager
   ```

2. Create a virtual environment and install dependencies (Python 3.8 or higher is required):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Run the application to verify your setup:
   ```bash
   python pdf_encryptor.py
   ```

## Making Changes

- Create a new branch for each change: `git checkout -b my-change`
- Keep changes focused; one pull request should address one concern.
- Follow the existing code style used in `pdf_encryptor.py`.
- Test the application manually before submitting, especially drag-and-drop, encryption, and backup flows.

## Reporting Issues

- Open an issue on GitHub with a clear description of the problem.
- Include steps to reproduce, expected behavior, actual behavior, and your environment (OS, Python version).
- For security vulnerabilities, please do **not** open a public issue; contact the maintainer privately instead.

## Submitting Pull Requests

1. Push your branch to your fork.
2. Open a pull request against the `main` branch.
3. Describe what the change does and why, and reference any related issues.
4. Be responsive to review feedback.

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).
