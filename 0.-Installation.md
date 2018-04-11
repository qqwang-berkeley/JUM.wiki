# Requirements: 
- Perl (5+) with modules `Array::Utils and Statistics::Descriptive` (see **_Additional Installation Tips_** below if needed)
- Samtools (1.3.1+)
- Bedtools (2.26.0+)
- R
- STAR (2.5.x+)
Make sure that these can be directly executed through your `PATH`.

# Installation:
- Download the JUM package to a local folder of choice (for example, `user/home/`) and unpack.  

---
### Additional Notes
- JUM exclusively uses RNA-seq reads mapped to splice junctions to construct statistical models and quantify AS changes, therefore the depth of RNA-seq datasets affects how many alternative splicing (AS) events will be found. We have successfully used Drosophila samples of as low as ~20M reads and human samples of as low as ~35M reads to detect hundreds to thousands of significantly changed AS events.
- JUM uses biological replicates to build statistical models. Ideally for each condition the user will have >= 2 replicates.  If not, refer to page X for a workaround. 

### Additional Installation Tips
- To install perl module using CPAN on a server without root access, do the following (assuming your linux system profile is named .profile, you may need to change that to be .bash_profile, .bashrc, etc.):
```bash
$ wget -O- http://cpanmin.us | perl - -l ~/perl5 App::cpanminus local::lib
$ eval `perl -I ~/perl5/lib/perl5 -Mlocal::lib`
$ echo 'eval `perl -I ~/perl5/lib/perl5 -Mlocal::lib`' >> ~/.profile
$ echo 'export MANPATH=$HOME/perl5/man:$MANPATH' >> ~/.profile
```
- To configure CPAN:
```bash
$ cpan
  > Would you like to configure as much as possible automatically? [yes] 
  > yes
  > What approach do you want?  (Choose 'local::lib', 'sudo' or 'manual')
  > [local::lib] local::lib
  > Would you like me to append that to /user/home/.bashrc now? [yes] 
  > yes
  > exit
```
- To install a perl module do:
```bash
$ cpanm Module::Name
```
For example, to install the two modules that JUM needs:
```bash
$ cpanm Array::Utils 
$ cpanm Statistics::Descriptive
```
