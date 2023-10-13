Docker has a default entrypoint which is /bin/sh -c but does not have a default command.

When you run docker like this: docker run -i -t ubuntu bash the entrypoint is the default /bin/sh -c, the image is ubuntu and the command is bash.

The command is run via the entrypoint. i.e., the actual thing that gets executed is /bin/sh -c bash. This allowed Docker to implement RUN quickly by relying on the shell's parser.

Later on, people asked to be able to customize this, so ENTRYPOINT and --entrypoint were introduced.

Everything after the image name, ubuntu in the example above, is the command and is passed to the entrypoint. When using the CMD instruction, it is exactly as if you were executing
docker run -i -t ubuntu <cmd>
The parameter of the entrypoint is <cmd>.

You will also get the same result if you instead type this command docker run -i -t ubuntu: a bash shell will start in the container because in the [ubuntu Dockerfile](https://github.com/dockerfile/ubuntu/blob/master/Dockerfile) a default CMD is specified:
CMD ["bash"].

As everything is passed to the entrypoint, you can have a very nice behavior from your images. @Jiri example is good, it shows how to use an image as a "binary". When using ["/bin/cat"] as entrypoint and then doing docker run img /etc/passwd, you get it, /etc/passwd is the command and is passed to the entrypoint so the end result execution is simply /bin/cat /etc/passwd.

Another example would be to have any cli as entrypoint. For instance, if you have a redis image, instead of running docker run redisimg redis -H something -u toto get key, you can simply have ENTRYPOINT ["redis", "-H", "something", "-u", "toto"] and then run like this for the same result: docker run redisimg get key.

[Share](https://stackoverflow.com/a/21564990)
[Improve this answer](https://stackoverflow.com/posts/21564990/edit)
Follow
[edited Feb 18, 2022 at 7:46](https://stackoverflow.com/posts/21564990/revisions)
[t0r0X](https://stackoverflow.com/users/265954/t0r0x)'s user avatar
t0r0X
4,23211 gold badge3838 silver badges3434 bronze badges
answered Feb 4, 2014 at 22:34
[creack](https://stackoverflow.com/users/884978/creack)'s user avatar
creack
117k1212 gold badges9797 silver badges7373 bronze badges
6
Not at all. ENTRYPOINT sets a metadata that can (but can be overridden) at runtime, so if you don't change anything, after starting your container, the result will be the same, however, RUN will be exectuted at build time and no matter what you do at runtime, it will be here. – 
[creack](https://stackoverflow.com/users/884978/creack)
 [Dec 29, 2015 at 15:07](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#comment56768097_21564990)
17
By default there's no ENTRYPOINT; whether a shell is used depends on the used form of the CMD command ([docs.docker.com/engine/reference/builder/#cmd](https://docs.docker.com/engine/reference/builder/#cmd)). – 
[Blaisorblade](https://stackoverflow.com/users/53974/blaisorblade)
 [Jan 13, 2016 at 22:29](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#comment57301544_21564990)
73
Thanks for this, the historical context helps a lot as I was struggling to remember the seemingly arcane rules about what is overridden and what is appended etc. A useful point for technical documentation writers everywhere: help the reader build a mental model of the system, don't just list facts and scenarios :-) – 
[ashirley](https://stackoverflow.com/users/6950/ashirley)
 [May 9, 2016 at 13:32](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#comment61775307_21564990)
190
This is a fabulous answer. I think Docker documentation should add this under a section called CMD vs ENTRYPOINT. – 
[Tarik](https://stackoverflow.com/users/44852/tarik)
 [Dec 28, 2016 at 19:37](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#comment69938760_21564990)
13
@Webman No. They are two different instructions. If they both exist, CMD would be treated as ENTRYPOINT’s parameters. – 
[Light.G](https://stackoverflow.com/users/8438999/light-g)
 [Sep 24, 2018 at 16:14](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#comment91908224_21564990)
[Show 12 more comments](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#)
1150

The ENTRYPOINT specifies a command that will always be executed when the container starts.

The CMD specifies arguments that will be fed to the ENTRYPOINT.

If you want to make an image dedicated to a specific command you will use ENTRYPOINT ["/path/dedicated_command"]

Otherwise, if you want to make an image for general purpose, you can leave ENTRYPOINT unspecified and use CMD ["/path/dedicated_command"] as you will be able to override the setting by supplying arguments to docker run.

For example, if your Dockerfile is:

FROM debian:wheezy
ENTRYPOINT ["/bin/ping"]
CMD ["localhost"]
Running the image without any argument will ping the localhost:

$ docker run -it test
PING localhost (127.0.0.1): 48 data bytes
56 bytes from 127.0.0.1: icmp_seq=0 ttl=64 time=0.096 ms
56 bytes from 127.0.0.1: icmp_seq=1 ttl=64 time=0.088 ms
56 bytes from 127.0.0.1: icmp_seq=2 ttl=64 time=0.088 ms
^C--- localhost ping statistics ---
3 packets transmitted, 3 packets received, 0% packet loss
round-trip min/avg/max/stddev = 0.088/0.091/0.096/0.000 ms
Now, running the image with an argument will ping the argument:

$ docker run -it test google.com
PING google.com (173.194.45.70): 48 data bytes
56 bytes from 173.194.45.70: icmp_seq=0 ttl=55 time=32.583 ms
56 bytes from 173.194.45.70: icmp_seq=2 ttl=55 time=30.327 ms
56 bytes from 173.194.45.70: icmp_seq=4 ttl=55 time=46.379 ms
^C--- google.com ping statistics ---
5 packets transmitted, 3 packets received, 40% packet loss
round-trip min/avg/max/stddev = 30.327/36.430/46.379/7.095 ms
For comparison, if your Dockerfile is:

FROM debian:wheezy
CMD ["/bin/ping", "localhost"]
Running the image without any argument will ping the localhost:

$ docker run -it test
PING localhost (127.0.0.1): 48 data bytes
56 bytes from 127.0.0.1: icmp_seq=0 ttl=64 time=0.076 ms
56 bytes from 127.0.0.1: icmp_seq=1 ttl=64 time=0.087 ms
56 bytes from 127.0.0.1: icmp_seq=2 ttl=64 time=0.090 ms
^C--- localhost ping statistics ---
3 packets transmitted, 3 packets received, 0% packet loss
round-trip min/avg/max/stddev = 0.076/0.084/0.090/0.000 ms
But running the image with an argument will run the argument:

docker run -it test bash
root@e8bb7249b843:/#
See this article from Brian DeHamer for even more details: https://www.ctl.io/developers/blog/post/dockerfile-entrypoint-vs-cmd/

[Share](https://stackoverflow.com/a/34245657)
[Improve this answer](https://stackoverflow.com/posts/34245657/edit)
Follow
answered Dec 12, 2015 at 22:17
[Daishi](https://stackoverflow.com/users/2003537/daishi)'s user avatar
Daishi
12.8k11 gold badge1919 silver badges2222 bronze badges
474
The ENTRYPOINT specifies a command that will always be executed when the container starts. The CMD specifies arguments that will be fed to the ENTRYPOINT. is a good to-the-point summary. – 
[Jingguo Yao](https://stackoverflow.com/users/431698/jingguo-yao)
 [Jan 4, 2016 at 14:26](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#comment56931731_34245657) 
26
ENTRYPOINT can also be overridden using --entrypoint flag. for e.g docker run -it --entrypoint bash test – 
[seenimurugan](https://stackoverflow.com/users/745401/seenimurugan)
 [Sep 4, 2018 at 16:15](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#comment91291289_34245657) 
12
I like your examples, it really helpful! – 
[Chau Giang](https://stackoverflow.com/users/10671200/chau-giang)
 [Aug 16, 2019 at 4:53](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#comment101505648_34245657)
3
@Jingguo Yao : What if CMD contains a command such as - CMD ["nginx","-g","daemon","off"]? Would it be chained? – 
[KMC](https://stackoverflow.com/users/3742750/kmc)
 [Aug 29, 2019 at 16:00](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#comment101869926_34245657)
5
ENTRYPOINT is often pointed to an entry script (rather than a command) that can do many useful things like: verify requirements before execution (like readyness probes on dependencies); proxy/wrap a command to validate it, or to change the executing user, or to change files' owner (for example when mounting hostPath on Minikube, by default files get overridden with UID/GID 1000:1000), etc.. – 
[Kamafeather](https://stackoverflow.com/users/3088045/kamafeather)
 [Nov 9, 2020 at 20:56](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#comment114500495_34245657) 
[Show 3 more comments](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#)
397

According to [docker docs](https://docs.docker.com/engine/reference/builder/#understand-how-cmd-and-entrypoint-interact),

Both CMD and ENTRYPOINT instructions define what command gets executed when running a container. There are few rules that describe their co-operation.

Dockerfile should specify at least one of CMD or ENTRYPOINT commands.
ENTRYPOINT should be defined when using the container as an executable.
CMD should be used as a way of defining default arguments for an ENTRYPOINT command or for executing an ad-hoc command in a container.
CMD will be overridden when running the container with alternative arguments.
The tables below shows what command is executed for different ENTRYPOINT / CMD combinations:

-- No ENTRYPOINT

╔════════════════════════════╦═════════════════════════════╗
║ No CMD                     ║ error, not allowed          ║
╟────────────────────────────╫─────────────────────────────╢
║ CMD ["exec_cmd", "p1_cmd"] ║ exec_cmd p1_cmd             ║
╟────────────────────────────╫─────────────────────────────╢
║ CMD ["p1_cmd", "p2_cmd"]   ║ p1_cmd p2_cmd               ║
╟────────────────────────────╫─────────────────────────────╢
║ CMD exec_cmd p1_cmd        ║ /bin/sh -c exec_cmd p1_cmd  ║
╚════════════════════════════╩═════════════════════════════╝
-- ENTRYPOINT exec_entry p1_entry

╔════════════════════════════╦══════════════════════════════════╗
║ No CMD                     ║ /bin/sh -c exec_entry p1_entry   ║
╟────────────────────────────╫──────────────────────────────────╢
║ CMD ["exec_cmd", "p1_cmd"] ║ /bin/sh -c exec_entry p1_entry   ║
╟────────────────────────────╫──────────────────────────────────╢
║ CMD ["p1_cmd", "p2_cmd"]   ║ /bin/sh -c exec_entry p1_entry   ║
╟────────────────────────────╫──────────────────────────────────╢
║ CMD exec_cmd p1_cmd        ║ /bin/sh -c exec_entry p1_entry   ║
╚════════════════════════════╩══════════════════════════════════╝
-- ENTRYPOINT ["exec_entry", "p1_entry"]

╔════════════════════════════╦═════════════════════════════════════════════════╗
║ No CMD                     ║ exec_entry p1_entry                             ║
╟────────────────────────────╫─────────────────────────────────────────────────╢
║ CMD ["exec_cmd", "p1_cmd"] ║ exec_entry p1_entry exec_cmd p1_cmd             ║
╟────────────────────────────╫─────────────────────────────────────────────────╢
║ CMD ["p1_cmd", "p2_cmd"]   ║ exec_entry p1_entry p1_cmd p2_cmd               ║
╟────────────────────────────╫─────────────────────────────────────────────────╢
║ CMD exec_cmd p1_cmd        ║ exec_entry p1_entry /bin/sh -c exec_cmd p1_cmd  ║
╚════════════════════════════╩═════════════════════════════════════════════════╝
[Share](https://stackoverflow.com/a/39408777)
[Improve this answer](https://stackoverflow.com/posts/39408777/edit)
Follow
[edited Nov 5, 2020 at 5:46](https://stackoverflow.com/posts/39408777/revisions)
answered Sep 9, 2016 at 9:52
[Rafaf Tahsin](https://stackoverflow.com/users/4814427/rafaf-tahsin)'s user avatar
Rafaf Tahsin
7,73244 gold badges2828 silver badges4545 bronze badges
2
@Danielo515 Both 'px_cmd' and 'exec_entry' are just dummy strings here. You may just notice that /bin/sh -c would be added to CMD as prefix while CMD written in executable syntax(not list syntax). – 
[Light.G](https://stackoverflow.com/users/8438999/light-g)
 [Sep 26, 2018 at 11:25](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#comment91972681_39408777)
3
ENTRYPOINT exec_entry p1_ent was wrongly explained. The shell form prevents any CMD or run command line arguments from being used - [docs.docker.com/engine/reference/builder/#entrypoint](https://docs.docker.com/engine/reference/builder/#entrypoint) – 
[Mariusz Miesiak](https://stackoverflow.com/users/264554/mariusz-miesiak)
 [Nov 18, 2019 at 10:40](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#comment104087354_39408777)
3
@MariuszMiesiak it's now updated. Thanks for your feedback. – 
[Rafaf Tahsin](https://stackoverflow.com/users/4814427/rafaf-tahsin)
 [Nov 22, 2019 at 5:28](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#comment104227805_39408777)
5
BTW: this answer definitely should be the accepted answer! (while [the current one](https://stackoverflow.com/a/21564990/9164010) claims that "Docker has a default entrypoint which is /bin/sh -c"…) – 
[ErikMD](https://stackoverflow.com/users/9164010/erikmd)
 [Jan 12, 2021 at 20:13](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#comment116146544_39408777)
2
Struggling to see the need for the two middle rows in each of the tables being duplicated. Is it just that the dummy commands differ or am I missing some actual info that gets introduced by this middle-row duplication? – 
[muthuh](https://stackoverflow.com/users/6548780/muthuh)
 [Jun 5, 2022 at 22:34](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#comment128092414_39408777)
[Show 4 more comments](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#)
213

Yes, that is a good question. I don't understand it fully yet, but:

I understand that ENTRYPOINT is the binary that is being executed. You can overide entrypoint by --entrypoint="".

docker run -t -i --entrypoint="/bin/bash" ubuntu
CMD is the default argument to container. Without entrypoint, default argument is command that is executed. With entrypoint, cmd is passed to entrypoint as argument. You can emulate a command with entrypoint.

# no entrypoint
docker run ubuntu /bin/cat /etc/passwd

# with entry point, emulating cat command
docker run --entrypoint="/bin/cat" ubuntu /etc/passwd
So, main advantage is that with entrypoint you can pass arguments (cmd) to your container. To accomplish this, you need to use both:

# Dockerfile
FROM ubuntu
ENTRYPOINT ["/bin/cat"]
and

docker build -t=cat .
then you can use:

docker run cat /etc/passwd
#              ^^^^^^^^^^^
#                   CMD
#          ^^^      
#          image (tag)- using the default ENTRYPOINT
[Share](https://stackoverflow.com/a/21558992)
[Improve this answer](https://stackoverflow.com/posts/21558992/edit)
Follow
[edited Oct 30, 2015 at 12:40](https://stackoverflow.com/posts/21558992/revisions)
[Community](https://stackoverflow.com/users/-1/community)'s user avatar
CommunityBot
111 silver badge
answered Feb 4, 2014 at 17:12
[Jiri](https://stackoverflow.com/users/39726/jiri)'s user avatar
Jiri
16.5k66 gold badges5252 silver badges6868 bronze badges
@Blauhirn In your case, you must add arguments to CMD in list syntax, and make sure the entrypoint you sepcified could parse your arguments in CMD. Usually, I add a '-h' argument to entrypoint. Then I may execute docker run image_name -h to show some help information of this image. – 
[Light.G](https://stackoverflow.com/users/8438999/light-g)
 [Sep 26, 2018 at 11:30](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#comment91972861_21558992)
[Add a comment](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#)
97

In a nutshell:

CMD sets default command and/or parameters to the entrypoint, which can be overwritten from command line when docker container runs (docker run example "override").
ENTRYPOINT command is overwritten before the image with its own command line flag (docker run --entrypoint="override" image). Then, all CMD arguments will be added after ENTRYPOINT as its parameters. In many cases, the entrypoint is set as sh -c. You can find this with docker inspect image -f '{{ .Config.Entrypoint }}'
Both can be combined. (docker run --entrypoint="/docker-entrypoint.sh" image arg1 arg2)
If you need more details or would like to see difference on example, there is a blog post that comprehensively compare CMD and ENTRYPOINT with lots of examples - https://codewithyury.com/docker-run-vs-cmd-vs-entrypoint/

[Share](https://stackoverflow.com/a/36383735)
[Improve this answer](https://stackoverflow.com/posts/36383735/edit)
Follow
[edited Apr 29 at 6:41](https://stackoverflow.com/posts/36383735/revisions)
[OneCricketeer](https://stackoverflow.com/users/2308683/onecricketeer)'s user avatar
OneCricketeer
181k1919 gold badges134134 silver badges249249 bronze badges
answered Apr 3, 2016 at 9:32
[upitau](https://stackoverflow.com/users/1804618/upitau)'s user avatar
upitau
1,06088 silver badges66 bronze badges
That's a great link! – 
[Ash K](https://stackoverflow.com/users/8644294/ash-k)
 [Dec 27, 2021 at 21:54](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#comment124624164_36383735)
2
entrypoint can be overwritten from command line using --entrypoint – 
[Olivier Boissé](https://stackoverflow.com/users/5521607/olivier-boiss%c3%a9)
 [Oct 2, 2022 at 18:09](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#comment130534684_36383735)
[Add a comment](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#)
91

Difference between CMD and ENTRYPOINT by intuition:

ENTRYPOINT: command to run when container starts.
CMD: command to run when container starts or arguments to ENTRYPOINT if specified.
Yes, it's confusing.

You can override any of them when running docker run.

Difference between CMD and ENTRYPOINT by example:

docker run -it --rm yourcontainer /bin/bash            <-- /bin/bash overrides CMD
                                                       <-- /bin/bash does not override ENTRYPOINT
docker run -it --rm --entrypoint ls yourcontainer      <-- overrides ENTRYPOINT with ls
docker run -it --rm --entrypoint ls yourcontainer  -la  <-- overrides ENTRYPOINT with ls and overrides CMD with -la
More on difference between CMD and ENTRYPOINT:

Argument to docker run such as /bin/bash overrides any CMD command we wrote in Dockerfile.

ENTRYPOINT cannot be overriden at run time with normal commands such as docker run [args]. The args at the end of docker run [args] are provided as arguments to ENTRYPOINT. In this way we can create a container which is like a normal binary such as ls.

So CMD can act as default parameters to ENTRYPOINT and then we can override the CMD args from [args].

ENTRYPOINT can be overriden with --entrypoint.

[Share](https://stackoverflow.com/a/41676550)
[Improve this answer](https://stackoverflow.com/posts/41676550/edit)
Follow
[edited May 28, 2021 at 13:51](https://stackoverflow.com/posts/41676550/revisions)
[András Aszódi](https://stackoverflow.com/users/465139/andr%c3%a1s-asz%c3%b3di)'s user avatar
András Aszódi
8,98655 gold badges4949 silver badges5050 bronze badges
answered Jan 16, 2017 at 12:34
[Tomer Ben David](https://stackoverflow.com/users/2793141/tomer-ben-david)'s user avatar
Tomer Ben David
8,31611 gold badge4444 silver badges2424 bronze badges
What does it mean "by intuition"? – 
[Valerio Bozz](https://stackoverflow.com/users/3451846/valerio-bozz)
 [Sep 15 at 5:46](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#comment135935619_41676550)
[Add a comment](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#)
77

I'll add my answer as an example1 that might help you better understand the difference.

Let's suppose we want to create an image that will always run a sleep command when it starts. We'll create our own image and specify a new command:

FROM ubuntu
CMD sleep 10
Building the image:

docker build -t custom_sleep .
docker run custom_sleep
# sleeps for 10 seconds and exits
What if we want to change the number of seconds? We would have to change the Dockerfile since the value is hardcoded there, or override the command by providing a different one:

docker run custom_sleep sleep 20
While this works, it's not a good solution, as we have a redundant "sleep" command. Why redundant? Because the container's only purpose is to sleep, so having to specify the sleep command explicitly is a bit awkward.

Now let's try using the ENTRYPOINT instruction:

FROM ubuntu
ENTRYPOINT sleep
This instruction specifies the program that will be run when the container starts.

Now we can run:

docker run custom_sleep 20
What about a default value? Well, you guessed it right:

FROM ubuntu
ENTRYPOINT ["sleep"]
CMD ["10"]
The ENTRYPOINT is the program that will be run, and the value passed to the container will be appended to it.

The ENTRYPOINT can be overridden by specifying an --entrypoint flag, followed by the new entry point you want to use.

Not mine, I once watched a tutorial that provided this example

[Share](https://stackoverflow.com/a/57640909)
[Improve this answer](https://stackoverflow.com/posts/57640909/edit)
Follow
[edited Jun 28, 2020 at 11:46](https://stackoverflow.com/posts/57640909/revisions)
answered Aug 24, 2019 at 19:19
[Maroun](https://stackoverflow.com/users/1735406/maroun)'s user avatar
Maroun
94.3k3030 gold badges189189 silver badges241241 bronze badges
3
Here is a link to the tutorial: [youtu.be/OYbEWUbmk90](https://youtu.be/OYbEWUbmk90). It might be usefull to future users. – 
[ChiPlusPlus](https://stackoverflow.com/users/4359068/chiplusplus)
 [Nov 16, 2019 at 10:16](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#comment104045273_57640909) 
4
Thank you! This explanation with the example was much clearer to me (a beginner to docker) than the accepted answer. – 
[typoerrpr](https://stackoverflow.com/users/4212710/typoerrpr)
 [Nov 1, 2020 at 10:30](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#comment114276905_57640909)
3
I think this answer is the best. It's so much more clear to me as noob in Docker than the rest of the answers. – 
[Rodyb](https://stackoverflow.com/users/7531322/rodyb)
 [Jul 29, 2021 at 15:31](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#comment121197714_57640909)
3
best explanation I was able to find in a web. Thanks a lot! – 
[vitali_li](https://stackoverflow.com/users/4937336/vitali-li)
 [Aug 26, 2021 at 19:01](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#comment121844253_57640909)
[Add a comment](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#)
74

There are some good answers for it. I want to explain it through demo per [Doc](https://phoenixnap.com/kb/docker-cmd-vs-entrypoint#:%7E:text=CMD%20is%20an%20instruction%20that,container%20with%20a%20specific%20executable)

CMD defines default commands and/or parameters for a container. CMD is an instruction that is best to use if you need a default command which users can easily override. If a Dockerfile has multiple CMDs, it only applies the instructions from the last one.
ENTRYPOINT is preferred when you want to define a container with a specific executable.
You cannot override an ENTRYPOINT when starting a container unless you add the --entrypoint flag.

CMD
Docker file

  FROM centos:8.1.1911

  CMD ["echo", "Hello Docker"]
Run result

$ sudo docker run <image-id>
Hello Docker
$ sudo docker run <image-id> hostname   # hostname is exec to override CMD
244be5006f32
ENTRYPOINT
Docker file

  FROM centos:8.1.1911

  ENTRYPOINT ["echo", "Hello Docker"]
Run result

$ sudo docker run <image-id>
Hello Docker
$ sudo docker run <image-id> hostname   # hostname as parameter to exec
Hello Docker hostname
There are many situations in which combining CMD and ENTRYPOINT would be the best solution for your Docker container. In such cases, the executable is defined with ENTRYPOINT, while CMD specifies the default parameter.
Docker file

  FROM centos:8.1.1911

  ENTRYPOINT ["echo", "Hello"]
  CMD ["Docker"]
Run result

$ sudo docker run <image-id>
Hello Docker
$ sudo docker run <image-id> Ben
Hello Ben
[Share](https://stackoverflow.com/a/65085042)
[Improve this answer](https://stackoverflow.com/posts/65085042/edit)
Follow
answered Dec 1, 2020 at 5:09
[zangw](https://stackoverflow.com/users/3011380/zangw)'s user avatar
zangw
44.3k2020 gold badges178178 silver badges215215 bronze badges
[Add a comment](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#)
31

The accepted answer is fabulous in explaining the history. I find this table explain it very well from [official doc on 'how CMD and ENTRYPOINT interact'](https://docs.docker.com/engine/reference/builder/#understand-how-cmd-and-entrypoint-interact): enter image description here

[Share](https://stackoverflow.com/a/44278035)
[Improve this answer](https://stackoverflow.com/posts/44278035/edit)
Follow
[edited May 31, 2017 at 10:39](https://stackoverflow.com/posts/44278035/revisions)
answered May 31, 2017 at 7:12
[Devs love ZenUML](https://stackoverflow.com/users/529187/devs-love-zenuml)'s user avatar
Devs love ZenUML
11.4k88 gold badges5353 silver badges6767 bronze badges
[Add a comment](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#)
22

I run across this and at the beginning I found it really confusing to be honest and I think this confusion comes from using the word "CMD" because in fact what goes there acts as argument. So after digging a little bit I understood how it works. Basically:

ENTRYPOINT --> what you specify here would be the command to be executed when you container starts. If you omit this definition docker will use /bin/sh -c bash to run your container.

CMD --> these are the arguments appended to the ENTRYPOINT unless the user specifies some custom argument, i.e: docker run ubuntu <custom_cmd> in this case instead of appending what's specified on the image in the CMD section, docker will run ENTRYPOINT <custom_cmd>. In case ENTRYPOINT has not been specified, what goes here will be passed to /bin/sh -c acting in fact as the command to be executed when starting the container.

As everything it's better to explain what's going on by examples. So let's say I create a simple docker image by using the following specification Dockerfile:

From ubuntu
ENTRYPOINT ["sleep"]
Then I build it by running the following:

docker build . -t testimg
This will create a container that everytime you run it sleeps. So If I run it as following:

docker run testimg
I'll get the following:

sleep: missing operand
Try 'sleep --help' for more information.
This happens because the entry point is the "sleep" command which needs an argument. So to fix this I'll just provide the amount to sleep:

docker run testimg 5
This will run correctly and as consequence the container will run, sleeps 5 seconds and exits. As we can see in this example docker just appended what goes after the image name to the entry point binary docker run testimg <my_cmd>. What happens if we want to pass a default value (default argument) to the entry point? in this case we just need to specify it in the CMD section, for example:

From ubuntu
ENTRYPOINT ["sleep"]
CMD ["10"]
In this case if the user doesn't pass any argument the container will use the default value (10) and pass it to entry point sleep.

Now let's use just CMD and omit ENTRYPOINT definition:

FROM ubuntu
CMD ["sleep", "5"]
If we rebuild and run this image it will basically sleeps for 5 seconds.

So in summary, you can use ENTRYPOINT in order to make your container acts as an executable. You can use CMD to provide default arguments to your entry point or to run a custom command when starting your container that can be overridden from outside by user.

[Share](https://stackoverflow.com/a/64803926)
[Improve this answer](https://stackoverflow.com/posts/64803926/edit)
Follow
answered Nov 12, 2020 at 12:27
[rkachach](https://stackoverflow.com/users/1313233/rkachach)'s user avatar
rkachach
16.6k66 gold badges4242 silver badges6767 bronze badges
[Add a comment](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#)
13

I would like to differentiate the differences between CMD, RUN & ENTRYPOINT in an effortless manner.

Let’s take an npm init example for node.

CMD :

Let’s assume below is the initial command we added in dockerfile

CMD [ "npm", "init" ]
Now, If I run docker run -t node npm install

It will override the npm init command from the dockerfile.

CMD [ "npm", "init" ] This will become  CMD [ "npm", "install" ]
It will execute the npm install command rather than npm init as it overrides with npm install.

Now, Let’s talk about

ENTRYPOINT :

Let’s assume the same command is added in docker file but with ENTRYPOINT

ENTRYPOINT [ "npm", "init" ]
Now, If I run docker run -t node install

It will append the npm init command with npm install in the dockerfile.

ENTRYPOINT [ "npm", "init" ] This will become  ENTRYPOINT [ "npm", "init", "install" ]
It will execute the both npm init & npm install commands.

To Sum-up :

RUN: This will execute while the image is generating. Used to install any dependencies like node_modules. Ex. RUN npm install

CMD : To use when you want to override the complete command

ENTRYPOINT: To use when you want to append some additional command.

[Share](https://stackoverflow.com/a/73020481)
[Improve this answer](https://stackoverflow.com/posts/73020481/edit)
Follow
[edited Jul 18, 2022 at 10:54](https://stackoverflow.com/posts/73020481/revisions)
answered Jul 18, 2022 at 10:02
[Maheshvirus](https://stackoverflow.com/users/4615540/maheshvirus)'s user avatar
Maheshvirus
6,81922 gold badges3939 silver badges4242 bronze badges
[Add a comment](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#)
9

I have read all answers and I want to summarize for better understanding at first glance like following:

Firstly, the whole command that gets executed in the container includes two parts: the command and the arguments

ENTRYPOINT defines the executable invoked when the container is started (for command)

CMD specifies the arguments that get passed to the ENTRYPOINT (for arguments)

In the [Kubernetes In Action](https://rads.stackoverflow.com/amzn/click/com/1617293725) book points an important note about it. (chapter 7)

Although you can use the CMD instruction to specify the command you want to execute when the image is run, the correct way is to do it through the ENTRYPOINT instruction and to only specify the CMD if you want to define the default arguments.

You can also read [this](https://goinbigdata.com/docker-run-vs-cmd-vs-entrypoint/) article for great explanation in a simple way

[Share](https://stackoverflow.com/a/60359815)
[Improve this answer](https://stackoverflow.com/posts/60359815/edit)
Follow
[edited Apr 12, 2020 at 6:55](https://stackoverflow.com/posts/60359815/revisions)
answered Feb 23, 2020 at 6:48
[fgul](https://stackoverflow.com/users/1909241/fgul)'s user avatar
fgul
5,87322 gold badges4646 silver badges3333 bronze badges
[Add a comment](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#)
8

Comments on EntryPoint function in [code](https://github.com/docker/docker/blob/670c8696a29825b23208496bd4d8e88b5faa7773/builder/dispatchers.go#L77)

// ENTRYPOINT /usr/sbin/nginx.

// Set the entrypoint (which defaults to sh -c) to /usr/sbin/nginx.

// Will accept the CMD as the arguments to /usr/sbin/nginx.

Another reference from documents

You can use the exec form of ENTRYPOINT to set fairly stable default commands and arguments and then use CMD to set additional defaults that are more likely to be changed.

Example:

FROM ubuntu:14.04.3
ENTRYPOINT ["/bin/ping"]
CMD ["localhost", "-c", "2"]
Build: sudo docker build -t ent_cmd .

CMD arguments are easy to override.

NO argument (sudo docker -it ent_cmd)                :  ping localhost 
argument    (sudo docker run -it ent_cmd google.com) :  ping google.com
.

To override EntryPoint argument, you need to supply entrypoint
sudo docker run -it --entrypoint="/bin/bash" ent_cmdd
p.s: In presence of EntryPoint, CMD will hold arguments to fed to EntryPoint. In absense of EntryPoint, CMD will be the command which will be run.

[Share](https://stackoverflow.com/a/34824638)
[Improve this answer](https://stackoverflow.com/posts/34824638/edit)
Follow
[edited Jun 20, 2020 at 9:12](https://stackoverflow.com/posts/34824638/revisions)
[Community](https://stackoverflow.com/users/-1/community)'s user avatar
CommunityBot
111 silver badge
answered Jan 16, 2016 at 7:32
[Tahir Rauf](https://stackoverflow.com/users/722564/tahir-rauf)'s user avatar
Tahir Rauf
48466 silver badges1616 bronze badges
[Add a comment](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#)
5

CMD:

CMD ["executable","param1","param2"]: ["executable","param1","param2"] is the first process.
CMD command param1 param2: /bin/sh -c CMD command param1 param2 is the first process. CMD command param1 param2 is forked from the first process.
CMD ["param1","param2"]: This form is used to provide default arguments for ENTRYPOINT.
ENTRYPOINT (The following list does not consider the case where CMD and ENTRYPOINT are used together):

ENTRYPOINT ["executable", "param1", "param2"]: ["executable", "param1", "param2"] is the first process.
ENTRYPOINT command param1 param2: /bin/sh -c command param1 param2 is the first process. command param1 param2 is forked from the first process.
As [creack](https://stackoverflow.com/users/884978/creack) said, CMD was developed first. Then ENTRYPOINT was developed for more customization. Since they are not designed together, there are some functionality overlaps between CMD and ENTRYPOINT, which often confuse people.

[Share](https://stackoverflow.com/a/34605662)
[Improve this answer](https://stackoverflow.com/posts/34605662/edit)
Follow
[edited May 23, 2017 at 12:03](https://stackoverflow.com/posts/34605662/revisions)
[Community](https://stackoverflow.com/users/-1/community)'s user avatar
CommunityBot
111 silver badge
answered Jan 5, 2016 at 6:42
[Jingguo Yao](https://stackoverflow.com/users/431698/jingguo-yao)'s user avatar
Jingguo Yao
7,41066 gold badges5050 silver badges6464 bronze badges
[Add a comment](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#)
2

Most people explain it perfectly here, so I won't repeat all the answers. But to get a good feeling I would suggest testing it yourself by looking at the processes in the container.

Create a tiny Dockerfile of the form:

FROM ubuntu:latest
CMD /bin/bash
Build it, run it in with docker run -it theimage and run ps -eo ppid,pid,args in the container. Compare this output to the output you receive from ps when using:

docker run -it theimage bash
Rebuilding the image but with ENTRYPOINT /bin/bash and running it in both ways
Using CMD ["/bin/bash"]
...
This way you will easily see the differences between all possible methods for yourself.

[Share](https://stackoverflow.com/a/55271859)
[Improve this answer](https://stackoverflow.com/posts/55271859/edit)
Follow
answered Mar 20, 2019 at 23:56
[Garo](https://stackoverflow.com/users/3956017/garo)'s user avatar
Garo
1,3391212 silver badges2121 bronze badges
[Add a comment](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#)
2

The official documentation of Dockerfile best practices does a great job explaining the differences. [Dockerfile best practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)

CMD:

The CMD instruction should be used to run the software contained by your image, along with any arguments. CMD should almost always be used in the form of CMD ["executable", "param1", "param2"…]. Thus, if the image is for a service, such as Apache and Rails, you would run something like CMD ["apache2","-DFOREGROUND"]. Indeed, this form of the instruction is recommended for any service-based image.

ENTRYPOINT:

The best use for ENTRYPOINT is to set the image’s main command, allowing that image to be run as though it was that command (and then use CMD as the default flags).

[Share](https://stackoverflow.com/a/60072612)
[Improve this answer](https://stackoverflow.com/posts/60072612/edit)
Follow
[edited Feb 29, 2020 at 9:01](https://stackoverflow.com/posts/60072612/revisions)
[ROOT](https://stackoverflow.com/users/896358/root)'s user avatar
ROOT
11.4k55 gold badges3030 silver badges4545 bronze badges
answered Feb 5, 2020 at 9:22
[MIYUKI NARAHARA](https://stackoverflow.com/users/9193464/miyuki-narahara)'s user avatar
MIYUKI NARAHARA
9111 silver badge66 bronze badges
[Add a comment](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#)
2

• A Dockerfile should specify at least one CMD or ENTRYPOINT instruction

• Only the last CMD and ENTRYPOINT in a Dockerfile will be used

• ENTRYPOINT should be defined when using the container as an executable

• You should use the CMD instruction as a way of defining default arguments for the command defined as ENTRYPOINT or for executing an ad-hoc command in a container

• CMD will be overridden when running the container with alternative arguments

• ENTRYPOINT sets the concrete default application that is used every time a container is created using the image

• If you couple ENTRYPOINT with CMD, you can remove an executable from CMD and just leave its arguments which will be passed to ENTRYPOINT

• The best use for ENTRYPOINT is to set the image's main command, allowing that image to be run as though it was that command (and then use CMD as the default flags)

[Share](https://stackoverflow.com/a/64019938)
[Improve this answer](https://stackoverflow.com/posts/64019938/edit)
Follow
answered Sep 23, 2020 at 1:55
[Thuan Tran](https://stackoverflow.com/users/2951657/thuan-tran)'s user avatar
Thuan Tran
35122 silver badges77 bronze badges
[Add a comment](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#)
1

CMD command mentioned inside Dockerfile file can be overridden via docker run command while ENTRYPOINT can not be.

[Share](https://stackoverflow.com/a/55589733)
[Improve this answer](https://stackoverflow.com/posts/55589733/edit)
Follow
answered Apr 9, 2019 at 9:42
[Anshul Singhal](https://stackoverflow.com/users/4398100/anshul-singhal)'s user avatar
Anshul Singhal
2,0012121 silver badges2525 bronze badges
10
docker run --help command says otherwise: --entrypoint string              Overwrite the default ENTRYPOINT of the image – 
[iomv](https://stackoverflow.com/users/4501268/iomv)
 [Aug 1, 2019 at 16:06](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#comment101118200_55589733)
[Add a comment](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#)
0

From rebuilding an OS image from scratch ( Just writing FROM scratch and copying the minimum file system with COPY in dockerfile) I came to know that,

If you don't specify ENTRYPOINT and CMD in your dockerfile, docker will use

/bin/sh -c
as the default ENTRYPOINT and will take CMD if you define CMD in docker file or pass command-line argument (which will override defined CMD) while running a container.

Suppose you pass an argument (or define CMD in dockerfile) ls then it will be fed to ENTRYPOINT. That is,

/bin/sh -c ls
/bin/sh -c is going to run whatever argument passed to it. You will get the output for "ls" command and the container will then exit.

The ubuntu image doesn't define ENTRYPOINT explicitly, so docker will user /bin/sh -c but contains CMD defined i.e bash.That means when you run the following command to run a container,

docker container run -it ubuntu
Docker actually uses ENTRYPOINT as  /bin/sh -c and then feeds it with bash and ultimately what runs is

/bin/sh -c bash
which starts the interactive bash terminal (only if -i flag is specified as above and optionally -t to get native terminal like experience)

when you provide arguments via command-line the bash gets replaced with whatever you pass and output is according to that, i.e

/bin/sh -c passed_argument
You can define custom ENTRYPOINT that will override the default one but then you need to use CMD accordingly.

In case of RUN command in dockerfile, it doesn't consider the defined ENTRYPOINT and CMD but runs the commands specified as they are provided to the interactive bash terminal in the intermediate container

[Share](https://stackoverflow.com/a/73510760)
[Improve this answer](https://stackoverflow.com/posts/73510760/edit)
Follow
[edited Aug 28, 2022 at 17:41](https://stackoverflow.com/posts/73510760/revisions)
answered Aug 27, 2022 at 11:52
[VB11](https://stackoverflow.com/users/16383981/vb11)'s user avatar
VB11
3711 silver badge55 bronze badges
[Add a comment](https://stackoverflow.com/questions/21553353/what-is-the-difference-between-cmd-and-entrypoint-in-a-dockerfile#)
[Highly active question](https://stackoverflow.com/help/privileges/protect-questions). Earn 10 reputation (not counting the [association bonus](https://meta.stackexchange.com/questions/141648/what-is-the-association-bonus-and-how-does-it-work)) in order to answer this question. The reputation requirement helps protect this question from spam and non-answer activity.
Not the answer you're looking for? Browse other questions tagged [docker](https://stackoverflow.com/questions/tagged/docker) or [ask your own question](https://stackoverflow.com/questions/ask).