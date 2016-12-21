Welcome to the greekfile wiki!

<a href="https://www.digitalocean.com/community/tutorials/how-to-setup-ruby-on-rails-with-postgres">Guide</a><br>
Setup- <a href="https://www.ruby-lang.org/en/documentation/installation/#rvm">Ruby RVM</a>

<a href="https://www.ruby-lang.org/en/downloads/">Download Ruby</a> and run these commands:<br>
$ ./configure<br>
$ make<br>
$ sudo make install<br>

<a href="http://www.enterprisedb.com/crossover-thankyou">Download PostgreSQL</a><br>
$ gem install pg<br>
$ gem install rails<br>
$ sudo su - postgres<br>
$ psql<br>
$ create role myapp with createdb login password 'password1';<br>

Get openssl<br>
$ rvm pkg install openssl<br>

Setup<br>
$ rake db:migrate<br>
$ rake db:setup<br>

Start server<br>
$ rails server<br>

GEM SETUP:<br>
Ultrahook- $ ultrahook stripe 3000