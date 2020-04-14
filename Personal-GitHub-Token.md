To release the project, it necessary to download the three DLL produce by the GitHub Actions script. These DLL are attached to the workflow as artifacts and can be downloaded through the Rest API. Before to use it, it's necessary to configure a personal github token.

To create your own personal token, edit the **settings** of your account. In the **Developer settings** section, click on the **Personal access token** and then on the **Generate new token**. Give a short description to this new token and check the following rights
- [ ] repo
  - [X] public_repo
