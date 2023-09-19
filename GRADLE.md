[Test Config](https://docs.gradle.org/current/dsl/org.gradle.api.tasks.testing.Test.html)

Scrap all gradle binaries(to populate your private repo)
```
import requests
from bs4 import BeautifulSoup

"""
pip3 install requests beautifulsoup4 
"""

vgm_url = 'https://services.gradle.org/distributions'
html_text = requests.get(vgm_url).text
soup = BeautifulSoup(html_text, 'html.parser')



for link in soup.find_all('a'):
	artifact = link.get('href')
	if artifact not in ('', '/', '/distributions'):
		print(artifact)
		url = "https://services.gradle.org/distributions{}".format(artifact)
		file = "./downloads{}".format(artifact)
		print('Downloaded: {} ---> {}'.format(url, file))
		r = requests.get(url, allow_redirects=True)
		with open(file, 'wb') as f:
		    f.write(r.content)
```