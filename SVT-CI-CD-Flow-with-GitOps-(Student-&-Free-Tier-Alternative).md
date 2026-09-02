Based on the architecture presented in class, here is how we can implement a similar CI/CD pipeline for Test-Driven Development using free tools and resources available via the [GitHub Student Developer Pack](https://education.github.com/pack).

## Tool Replacement Strategy

| Slide Component | Original Tool | Free or Student Pack Alternative | Access Method |
| :--- | :--- | :--- | :--- |
| **Source Control** | GitHub | **GitHub** | Free by default (Pro tier via Student Pack) |
| **CI Server** | Jenkins / Travis CI | **GitHub Actions** or **Jenkins** | Free by default / Open-source |
| **Artifact Registry** | JFrog Artifactory | **GitHub Packages** | Free by default for public/student repos |
| **Load Testing** | Apache JMeter | **Apache JMeter** | Open-source and free by default |
| **Browser Testing** | Sauce Labs | **BrowserStack** | 1-year free Automate Mobile Plan via Student Pack |
| **Database** | IBM DB2 | **MongoDB Atlas** or PostgreSQL | $50 Atlas credit via Student Pack / Free open-source |
| **GitOps Agent** | Argo CD | **Argo CD** | Open-source and free by default |
| **Deployment Target**| OpenShift (OCP) | **DigitalOcean** or **Microsoft Azure** | $100 DigitalOcean credit or Azure student credits |

## Continuous Integration (CI) Flow

* **Version Control:** Developers commit code to GitHub, which serves as the source of truth for both application code and infrastructure configurations. 
* **Automated Testing:** Configure GitHub Actions (replacing Travis CI) to trigger automatically on every pull request. This environment will compile the code and execute your TDD unit test suites.
* **Integration & UI Tests:** The CI pipeline spins up a test database (using a free PostgreSQL container or your student MongoDB Atlas tier). It then executes performance scripts using Apache JMeter. For UI testing, integrate your free Student Pack BrowserStack account to run automated cross-browser tests.
* **Artifact Creation:** Upon successful testing, GitHub Actions builds the final Docker image and pushes it directly to GitHub Packages, serving as your free alternative to JFrog Artifactory.

## Continuous Deployment (CD) Flow

* **Manifest Updates:** The team updates the Kubernetes deployment YAML files in a designated GitHub configuration repository to reference the new container image tag.
* **GitOps Synchronization:** Argo CD is installed on your cluster and configured to continuously monitor the GitHub repository for state changes. 
* **Automated Rollout:** When Argo CD detects the updated YAML, it automatically pulls the changes and applies them. Instead of utilizing a paid enterprise OpenShift environment, Argo and your application will run on a standard Kubernetes cluster hosted via your free DigitalOcean or Azure student credits.