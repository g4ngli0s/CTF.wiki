### ==================================================
### Web VI (175pts) write-up
### CTF: CIBERSEG 2017
### URL: https://ciberseg.uah.es/ctf.html
### CAT: web
### ==================================================

Alguien ha cometido un error al programar esta web.

http://retos.ciberseg.uah.es:81

o

http://yuki.ddom.me:81/


***

Somebody did a mistake while coding this web:

http://retos.ciberseg.uah.es:81

or

http://yuki.ddom.me:81/


***

## (1) RECONNAISSANCE

In order to perform the reconnaissance phase, we use Burp Suite as a proxy and Iceweasel as a browser in Kali Linux. We configure Iceweasel to use Burp as a proxy.

We perform a first request to the site and see that there is a form with only a field asking for the name of an artist. There seems to be a database running in the backend, which stores names of artists and disks.

Burp intercepts the request and the response, so we are able to analyze them:

REQUEST 1:

    GET / HTTP/1.1
    Host: retos.ciberseg.uah.es:81
    User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:43.0) Gecko/20100101 Firefox/43.0 Iceweasel/43.0.4
    Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
    Accept-Language: en-US,en;q=0.5
    Accept-Encoding: gzip, deflate
    Connection: close
   Cache-Control: max-age=0

RESPONSE 1:

    X-Powered-By: Phusion Passenger 5.1.1
    Status: 200 OK
    Vary: Accept-Encoding
    Content-Length: 443
    Connection: close
    Content-Type: text/html; charset=utf-8
    
    <!doctype html>
    <title>Reto</title>
    <link rel=stylesheet type=text/css href="/static/style.css">
    <div class=page>
      <h1>Buscador de discos de mÃºsica por artista</h1>
      
       <form action="/lista">
           Artista:<br>
           <input type="text" name="name" value="Pink Floyd">
           <br>
           <input type="text" name="title" value="title" hidden="hidden"  readonly>
           <br>
           <button type="submit">Submit</button>
       </form>   
    </div>

We also see that the form has two entry points: a visible field 'name' and a hidden field 'title' (readonly).

Now we enter 'Pink Floyd' in the visible field, press the 'Submit' button and analyze the results in Burp.

REQUEST 2:

    GET /lista?name=Pink+Floyd&title=title HTTP/1.1
    Host: retos.ciberseg.uah.es:81
    User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:43.0) Gecko/20100101 Firefox/43.0 Iceweasel/43.0.4
    Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
    Accept-Language: en-US,en;q=0.5
    Accept-Encoding: gzip, deflate
    Referer: http://retos.ciberseg.uah.es:81/
    Connection: close

RESPONSE 2:

    HTTP/1.1 200 OK
    Date: Sun, 22 Jan 2017 10:33:00 GMT
    Server: Apache/2.4.18 (Ubuntu)
    X-Powered-By: Phusion Passenger 5.1.1
    Status: 200 OK
    Vary: Accept-Encoding
    Content-Length: 98
    Connection: close
    Content-Type: text/html; charset=utf-8

    <h1> Encontrados los siguientes discos: </h1>

    <li>Animals</li>

    <li>Dark Side of The Moon</li>

We see that the request includes both fields 'name' and 'title', so the sentence build in the backend database should be something like:

    SELECT title FROM <database> WHERE <name>=name

That is, 'title' seems to be the name of a column and 'name' the row of another column '<name>'. At this point, we have no connaissance of the real names of <database> and <name>.
