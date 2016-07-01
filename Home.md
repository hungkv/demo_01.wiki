
###Software versions used:
* Ruby 2.1.0
* Rails 4.2.0
* Centos 5.11
* Nginx 0.8.55
* Unicorn 5.1.0
* Capistrano 3.4.1
* Redis 3.0.4

### I. Preparation environment
  **1. Install rbenv**
```
  sudo yum install -y git-core zlib zlib-devel gcc-c++ patch readline readline-devel libyaml-devel libffi-devel openssl-devel make bzip2 autoconf automake libtool bison curl sqlite-devel
  cd
  git clone git://github.com/sstephenson/rbenv.git .rbenv
  echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.zshrc
  echo 'eval "$(rbenv init -)"' >> ~/.zshrc
  exec $SHELL
  
  # Install the ruby-build plugin for easy building of rubies.
  mkdir -p ~/.rbenv/plugins
  cd !$
  git clone git://github.com/sstephenson/ruby-build.git
```
**2. Install Ruby**
```
  rbenv install -v 2.1.0
  rbenv rehash
  # Try out a ruby.
  rbenv shell 2.1.0
  rbenv global 2.1.0
  gem install bundle
  gem install unicorn
```
**3. Install Rails**
```
  gem install rails -v 4.2.6
``` 
**4. Install Node**
  ```
  wget http://nodejs.org/dist/v0.10.30/node-v0.10.30.tar.gz
  tar xzvf node-v* && cd node-v*
  sudo yum install gcc gcc-c++
  ./configure
  make
  sudo make install
  ```
**5. Install Nginx**
```
  sudo yum install nginx
```
**6. Create a deploy user on your VPS.**
 ```
  root@remote $ adduser deploy
  root@remote $ adduser deploy sudo
  root@remote $ sudo su deploy
 ```
**7. Setup all of the SSH keys**
```
  deploy@remote $ cd
  deploy@remote $ mkdir .ssh
  user@local $ cat ~/.ssh/id_rsa.pub | ssh -p 22 deploy@162.xxx.xxx.xx 'cat >> ~/.ssh/authorized_keys'
```
**8.Create the directories and shared files needed for Capistrano deployment**
```
  deploy@remote $ sudo mkdir /var/www
  deploy@remote $ sudo chown deploy /var/www
  deploy@remote $ mkdir -p /var/www/er_backend/shared/config    #Make the shared config directory.
  deploy@remote $ mkdir -p /var/www/er_backend/shared/config    #Make log directory for unicorn log
  sudo vim /var/www/er_backend/shared/config/database.yml       #Create the shared database.yml file
```
- Create the shared secrets.yml file and put in the secret key
```
 # sudo vim /var/www/er_backend/shared/config/secrets.yml
  production:
  secret_key_base:XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```
- Add the RAILS_ENV variable to .bashrc so Unicorn can load the right environment.
```
  deploy@remote $ echo 'export RAILS_ENV=production' >> ~/.bashrc
  deploy@remote $ source ~/.bashrc
```  

**9. Configure and restart Nginx.**
```
#deploy@remote $ sudo vim /etc/nginx/sites-available/default
  upstream app {
  server unix:/tmp/unicorn.er_backend.sock fail_timeout=0;
}
server {
  listen 80;
  server_name localhost;
  root /var/www/er_backend/current/public;
  try_files $uri/index.html $uri @app;
  location @app {
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Host $http_host;
    proxy_redirect off;
    proxy_pass http://app;
  }
  error_page 500 502 503 504 /500.html;
  client_max_body_size 4G;
  keepalive_timeout 10;
}
```
- Restart nginx
```
  deploy@remote $ sudo service nginx restart
```
**10. Install and configure Capistrano and Unicorn**
 ```
  gem 'unicorn'
  group :development do
    gem 'capistrano-rails'
    gem 'capistrano-rbenv'
    gem 'capistrano3-unicorn'
  end
```
- Run bundle: 
```
  bundle install 
  cap install
```
- config/deploy.rb, set the application, repo_url, deploy_to: 
```
# config valid only for current version of Capistrano
lock "3.4.1"

set :application, "er_backend"
set :repo_url, "git@github.com:eventregist/er_backend.git"
set :deploy_to, "/var/www/er_backend"
set :linked_files, fetch(:linked_files, []).push("config/database.yml", "config/secrets.yml", "config/.env")
set :linked_dirs, fetch(:linked_dirs, []).push("log", "tmp/pids", "tmp/cache", "tmp/sockets", "vendor/bundle", "public/system")
set :format, :pretty
set :log_level, :info
# set :scm, :git
set :branch, "master"
set :rbenv_type, :user # :system or :user
set :rbenv_ruby, "2.1.0"
set :rbenv_prefix, "RBENV_ROOT=#{fetch(:rbenv_path)} RBENV_VERSION=#{fetch(:rbenv_ruby)} #{fetch(:rbenv_path)}/bin/rbenv exec"
set :rbenv_map_bins, %w{rake gem bundle ruby rails}
set :rbenv_roles, :all # default value
set :rvm_ruby_string, "ruby-2.1.0"

namespace :deploy do
  desc "link dotenv"
  task :link_dotenv do
    on roles(%w{app}) do
      execute "ln -s /var/www/er_backend/shared/config/.env #{release_path}/.env"
    end
  end

  desc "update dotenv file"
  task :update_dotenv do
    on roles(%w{app}) do
      within release_path do
        with rails_env: fetch(:rails_env) do
          execute "ln -s /var/www/er_backend/shared/config/.env #{release_path}/.env"
        end
      end
    end
  end

  before :updated, :update_dotenv

  after :restart, :clear_cache do
    on roles(:web), in: :groups, limit: 3, wait: 10 do
      # Here we can do anything such as:
      # within release_path do
      #   execute :rake, "cache:clear"
      # end
    end
  end

end
```
- Add require statements in Capfile. This will make it work with RVM and add extra rake tasks to Capistrano.
```
  require 'capistrano/rails'
  require 'capistrano/rbenv'
  require 'capistrano3/unicorn'
```
- Add server to config/deploy/production.rb
```  
  server 'xx.x.x.xx', user: '[deployer]', roles: %w{app db web}
  set :unicorn_rack_env, -> { "production" }
```
- Create a the unicorn configuration file in config/unicorn/production.rb
```
  working_directory '/var/www/er_backend/current'
  pid '/var/www/er_backend/current/tmp/pids/unicorn.pid'
  stderr_path '/var/www/er_backend/log/unicorn.log'
  stdout_path '/var/www/er_backend/log/unicorn.log'
  listen '/tmp/unicorn.er_backend.sock'
  worker_processes 2
  timeout 30

  before_fork do |server, worker|
    old_pid = "#{server.config[:pid]}.oldbin"
    if old_pid != server.pid
      begin
      sig = (worker.nr + 1) >= server.worker_processes ? :QUIT : :TTOU
      Process.kill(sig, File.read(old_pid).to_i)
      rescue Errno::ENOENT, Errno::ESRCH
      end
    end
  end

```
That file do:
* Set the working directory of the app.
* Set the unicorn pid file location. That contains the id of the unicorn process.
* The unicorn log files.
* The socket file that connects to Nginx.
* The number of workers each master process will spawn.
* The amount of time a request is given before Unicorn kills the process.
* A before fork that kills the old process when a new process is started, so we can achieve zero downtime deploys.
- Run cap production deploy:check to make sure all your files and directories are in place. Everything should be successful.
```
user@local $ cap production deploy:check
user@local $ cap production deploy
```