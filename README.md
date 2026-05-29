Python APi to Do some Automation task in gitlab

Reference Link : https://pytutorial.com/automate-gitlab-with-python-api-guide/
               : https://www.linkedin.com/pulse/headless-gitlab-automation-choosing-right-tool-job-sridhar-kulkarni-lj9fc/

1. Install PAckage MAnger for Gitlab
pip install python-gitlab

2. Connect with Gitlab

import os
import gitlab

# It's best to load the token from an environment variable
private_token = os.getenv('GITLAB_PRIVATE_TOKEN')
# For a self-managed GitLab instance, specify the URL
gl = gitlab.Gitlab('https://gitlab.example.com', private_token=private_token)

# For GitLab.com, you can use this simpler form
# gl = gitlab.Gitlab(private_token=private_token)

# Test the connection by fetching the current user
user = gl.user
print(f"Connected as: {user.username}")

3. To list all projects you have access to

projects = gl.projects.list(per_page=20, get_all=False)
for project in projects:
    print(f"{project.id}: {project.name} - {project.web_url}")

4. Create a New project in Gitlab

project_data = {
    'name': 'My-Awesome-API-Project',
    'description': 'A project created via the Python API',
    'visibility': 'private', # Can be 'private', 'internal', or 'public'
}
new_project = gl.projects.create(project_data)
print(f"Project created! ID: {new_project.id}, URL: {new_project.web_url}")

5. Create a new User

new_user = gl.users.create({
    'email': 'new.dev@company.com',
    'username': 'newdev',
    'name': 'New Developer',
    'password': 'a_strong_password_here' # In reality, generate this securely
})
print(f"User created: {new_user.username}")

6. To create a issue in project

project = gl.projects.get(45)
# Create a new issue in that project
new_issue = project.issues.create({
    'title': 'Implement new login feature',
    'description': 'We need to add OAuth2 support to the login page.',
    'labels': ['feature', 'backend']
})
print(f"Issue created: {new_issue.iid} - {new_issue.web_url}")

7. Trigger Pipeline for specific branch

pipeline = project.pipelines.create({'ref': 'main'})
print(f"Pipeline triggered: {pipeline.id}, Status: {pipeline.status}")
# You can later poll for its status
pipeline.refresh()
print(f"Latest status: {pipeline.status}")

8. Create variable 

variable = project.pipeline_variables.create({
    'key': 'DEPLOY_KEY',
    'value': 'supersecret123',
    'protected': True, # Only exposed to protected branches/tags
    'masked': True # Value is masked in job logs
})
print(f"Variable {variable.key} created.")

9. Automated Project Bootstrap

def bootstrap_project(project_name, description, group_path=None):
    """Creates a new project with a standard configuration."""
    gl = gitlab.Gitlab(private_token=os.getenv('GITLAB_TOKEN'))

    # 1. Create the project
    project_data = {'name': project_name, 'description': description}
    if group_path:
        # Find the group and create the project inside it
        group = gl.groups.get(group_path)
        project_data['namespace_id'] = group.id
    new_project = gl.projects.create(project_data)
    print(f"✅ Project '{project_name}' created.")

    # 2. Add a .gitignore file for Python
    new_project.files.create({
        'file_path': '.gitignore',

    


