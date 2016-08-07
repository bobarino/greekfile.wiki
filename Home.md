Welcome to the greekfile wiki!

Setup- <a href="https://www.ruby-lang.org/en/documentation/installation/#rvm">Ruby RVM</a>

<a href="https://www.ruby-lang.org/en/downloads/">Download Ruby</a> and run these commands:<br>
$ ./configure<br>
$ make<br>
$ sudo make install<br>

<a href="http://www.enterprisedb.com/crossover-thankyou">Download PostgreSQL</a>
$ gem install pg<br>
$ gem install rails<br>
$ sudo su - postgres<br>
$ psql<br>
$ create role myapp with createdb login password 'password1';

Get openssl<br>
$ rvm pkg install openssl

Setup<br>
$ rake db:migrate
$ rake db:setup