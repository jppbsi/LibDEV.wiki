LibDEV can be easily installed in Unix-based systems by just following these steps:

 * Install LibOPF Library at https://github.com/jppbsi/LibOPF. Type <code>cd LibOPF</code>, and then type <code>make</code> to build it. 

 * Install LibDEEP Library at https://github.com/jppbsi/LibDEEP. Type <code>cd LibDEEP</code>, and then type <code>make</code> to build it. 

 * Install LibOPT Library at https://github.com/jppbsi/LibOPT. Type <code>cd LibOPT</code>, and then type <code>make</code> to build it. 

 * Now, simply <code>git clone</code> this project. The system will create a directory named **LibDEV**. Type <code>cd LibDEV</code>, and then type <code>make</code> to build it.

Note that in order to build LibDEV, you need to add the following environment variables to your <code>.bashrc</code> or <code>.bash_profile</code>:

 * <code>export OPF_DIR=/home/username/path/to/LibOPF</code>

 * <code>export LIBDEEP_DIR=/home/username/path/to/LibDEEP</code>

 * <code>export OPT_DIR=/home/username/path/to/LibOPT</code>

However, you may find installation issues under OS X. If you have any problem, please let us know. It is advised to use GNU/gcc compiler, instead the one available from Xcode. [Here there is a nice tutorial to install GNU/gcc on OS X systems.](http://www.ficksworkshop.com/blog/14-coding/65-installing-gcc-on-mac)