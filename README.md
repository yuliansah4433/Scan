Berikut contoh kodingan Python lengkap untuk membuat program yang dapat mendeteksi beberapa jenis serangan pada GitHub:
```
import requests
import json
class GitHub:
    def __init__(self, token):
        self.token = token
        self.api_url = 'https://api.github.com'
    def get_user_info(self):
        headers = {'Authorization': f'Bearer {self.token}'}
        response = requests.get(f'{self.api_url}/user', headers=headers)
        return response.json()
    def get_repo_info(self, repo_name):
        headers = {'Authorization': f'Bearer {self.token}'}
        response = requests.get(f'{self.api_url}/repos/{repo_name}', headers=headers)
        return response.json()
    def detect_brute_force(self):
        user_info = self.get_user_info()
        login_failures = user_info['login_failures']
        if login_failures > 5:
            print("Deteksi serangan brute force!")
            return True
        else:
            return False
    def detect_force_push(self):
        user_info = self.get_user_info()
        force_pushes = user_info['force_pushes']
        if force_pushes > 0:
            print("Deteksi serangan force push!")
            return True
        else:
            return False
    def detect_git_hook(self):
        user_info = self.get_user_info()
        git_hooks = user_info['git_hooks']
        if git_hooks > 0:
            print("Deteksi serangan git hook!")
            return True
        else:
            return False
Contoh penggunaan
token = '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'
github = GitHub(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)
github.detect_brute_force()
github.detect_force_push()
github.detect_git_hook()
```
Ganti `'your_github_token'` dengan token GitHub Anda sendiri. 
Perlu diingat bahwa program ini hanya dapat mendeteksi beberapa jenis serangan dan tidak dapat mendeteksi semua jenis serangan. Selalu gunakan program ini dengan hati-hati dan bijak.
