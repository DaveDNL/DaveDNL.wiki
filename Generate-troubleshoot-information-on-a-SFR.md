In a classic ASA setup with Firepower enabled, it can sometimes be more convenient to generate the troubleshoot information on the SFR then to do generate it from the Firepower Management Center.<br>

To do this first connect to the SFR by means of SSH.<br>
From the console give the following command;<br>

`system generate-troubleshoot all`<br>

The following output is shown;<br>

`Starting /usr/local/sf/bin/sf_troubleshoot.pl...`<br>
`Please, be patient.  This may take several minutes.`<br>
`The troubleshoot option code specified is ALL.`<br>


`Troubleshooting information successfully created at /var/common/results-05-16-2017--102609.tar.gz`<br>

Go into "expert" mode and use SCP to send the troubleshoot file to a jumphost.<br>

`sudo scp /var/common/results-05-16-2017--102609.tar.gz [user]@[hostname jumphost]:/home/[your username]/`
