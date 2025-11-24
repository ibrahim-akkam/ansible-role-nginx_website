<div>

<h1>nginx_website – Ansible Role</h1>

<p>
This Ansible role installs and configures the Nginx web server on Debian/Ubuntu systems. 
It also deploys static website content (HTML files) and manages the Nginx service. 
The role is simple, clean, and suitable for beginners as well as production environments.
</p>

<hr>

<h2>Features</h2>
<ul>
  <li>Installs Nginx</li>
  <li>Creates website root directory</li>
  <li>Deploys HTML website files</li>
  <li>Renders a custom Nginx server block using Jinja2</li>
  <li>Enables and starts the Nginx service</li>
  <li>Reloads Nginx when configuration or content changes</li>
  <li>Disables the default Nginx site</li>
  <li>Fully configurable through Ansible variables</li>
</ul>

<hr>

<h2>Requirements</h2>
<ul>
  <li>Ubuntu or Debian server</li>
  <li>SSH key authentication (recommended)</li>
  <li>Python installed on the target system</li>
  <li>Ansible 2.9 or newer</li>
</ul>

<hr>

<h2>Role Variables</h2>

<h3>Basic Website Settings</h3>

<table>
<thead>
<tr>
  <th>Variable</th>
  <th>Default</th>
  <th>Description</th>
</tr>
</thead>
<tbody>
<tr>
  <td><code>nginx_site_name</code></td>
  <td><code>"mysite"</code></td>
  <td>Name of the website / virtual host</td>
</tr>
<tr>
  <td><code>nginx_root</code></td>
  <td><code>/var/www/{{ nginx_site_name }}</code></td>
  <td>Root directory of the website</td>
</tr>
<tr>
  <td><code>nginx_index_file</code></td>
  <td><code>"index.html"</code></td>
  <td>Default home page file</td>
</tr>
<tr>
  <td><code>nginx_server_name</code></td>
  <td><code>"_"</code></td>
  <td>Domain name (<code>_</code> = any)</td>
</tr>
<tr>
  <td><code>nginx_listen_port</code></td>
  <td><code>80</code></td>
  <td>Port Nginx listens on</td>
</tr>
</tbody>
</table>

<h3>Website Content Files</h3>

<p>HTML files must be placed inside the <code>files/</code> directory.</p>

<pre>
files/
  index.html
  about.html
</pre>

<p>Define them like this:</p>

<pre><code>website_files:
  - src: index.html
    dest: index.html
  - src: about.html
    dest: about.html
</code></pre>

<h3>File Ownership</h3>

<table>
<thead>
<tr>
  <th>Variable</th>
  <th>Default</th>
  <th>Description</th>
</tr>
</thead>
<tbody>
<tr>
  <td><code>nginx_web_user</code></td>
  <td><code>"www-data"</code></td>
  <td>User owning the website files</td>
</tr>
<tr>
  <td><code>nginx_web_group</code></td>
  <td><code>"www-data"</code></td>
  <td>Group owning the website files</td>
</tr>
</tbody>
</table>

<h3>Disable Default Nginx Site</h3>

<pre><code>nginx_disable_default: true
</code></pre>

<hr>

<h2>Directory Structure</h2>

<pre>
nginx_website/
├── defaults/
│   └── main.yml
├── files/
│   ├── index.html
│   └── about.html
├── handlers/
│   └── main.yml
├── tasks/
│   └── main.yml
├── templates/
│   └── site.conf.j2
├── meta/
│   └── main.yml
└── README.md
</pre>

<hr>

<h2>Example Inventory (Safe for Galaxy)</h2>

<pre><code>[webservers]
server1 ansible_host=192.168.1.10 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_ed25519

[webservers:vars]
ansible_become=true
ansible_become_method=sudo
</code></pre>

<hr>

<h2>Example Playbook</h2>

<pre><code>- name: Deploy Nginx website
  hosts: webservers
  become: true

  roles:
    - nginx_website
</code></pre>

<p>Run the playbook:</p>

<pre><code>ansible-playbook -i inventory.ini playbook.yml
</code></pre>

<hr>

<h2>Notes</h2>
<ul>
  <li>Place your HTML files inside the <code>files/</code> directory</li>
  <li>You can override any variable in inventory or playbook</li>
  <li>If sudo password is required, run the playbook with: <br>
  <code>ansible-playbook -i inventory.ini playbook.yml -K</code></li>
</ul>

<hr>

<h2>License</h2>
<p>MIT</p>

<h2>Author</h2>
<p>Ibrahim Akkam</p>

</div>
