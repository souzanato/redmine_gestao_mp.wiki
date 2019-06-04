```sh
# Na pasta raiz do redmine
cd plugins
git clone https://github.com/souzanato/redmine_gestao_mp.git
cd redmine_gestao_mp
git checkout tags/v0.0.5

# De volta à pasta raiz do redmine
bundle install && RAILS_ENV=<development|production> rake redmine:plugins:redmine_gestao_mp:install

# Reiniciar o servidor WEB
sudo service httpd restart

# As configurações iniciais atribuem todas as funcionalidades ao perfil de Gerente
```
