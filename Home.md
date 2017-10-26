Moodle Plugin - User-IP mapping quiz access rule

Need ->

1) If we want to restrict a user to attempt the quiz only from a pre-allocated location(e.g IP address).
2) To have a record of from which all locations the quiz was attempted and by whom.

Solution ->

Users appearing for the quiz need to be mapped with an IP address.

Installation ->

1) Download and unzip the zip file.
2) Place the plugin folder in the " /mod/quiz/accessrule " subdirectory.
3) Remove the accessrule_navigation_patch.txt file from the " /mod/quiz/accessrule/useripmapping " subdirectory and place it under " /mod/quiz/ ".
4) Apply the patch by 

   i) navigating to the folder
  ii) executing following command in the command prompt
       patch -p1 < accessrule_navigation_patch.txt


<img alt="" class="img-responsive" src="https://moodle.org/draftfile.php/2813149/user/draft/719237543/m1.png"/>
Fig. 1


<img alt="" class="img-responsive" src="https://moodle.org/draftfile.php/2813149/user/draft/719237543/m2.png"/>
Fig. 2
       

5) Visit http://yoursite.com/admin to finish the installation
6) Complete the installation by clicking on “Upgrade Moodle database now”,click on continue after the 
    success notification appears on the page.

<img alt="" class="img-responsive" src="https://moodle.org/draftfile.php/2813149/user/draft/719237543/m3.png"/>
Fig. 3


<img alt="" class="img-responsive" src="https://moodle.org/draftfile.php/2813149/user/draft/719237543/m4.png"/>
Fig. 4

Usage ->

To use this plugin,follow below two steps.

1) Enable "Enable user-IP mapping",in Quiz Settings(it can be done while creating the quiz
     or after creating,by visiting Edit Settings)
2) Check "Allow Unmapped" if you want to allow the unmapped users to attempt the quiz.If left 
    unchecked,unmapped users would not be allowed to attempt the quiz.

<img alt="" class="img-responsive" src="https://moodle.org/draftfile.php/2813149/user/draft/719237543/m5.png"/>
Fig. 5

3) User-IP mapping can be managed in the quiz administration block.
    Quiz administration block->Access Rule->User-IP Mapping->Import user-IP mappings.

<img alt="" class="img-responsive" src="https://moodle.org/draftfile.php/2813149/user/draft/719237543/m6.png"/>
Fig. 6




<img alt="" class="img-responsive" src="https://moodle.org/draftfile.php/2813149/user/draft/719237543/m7.png"/>
Fig. 7



<img alt="" class="img-responsive" src="https://moodle.org/draftfile.php/2813149/user/draft/719237543/m8.png"/>
Fig. 8

4) User-IP mappings are quiz dependent.For every quiz you wish to use this plugin,a mapping list should be 
    uploaded again from their respective quiz administration block.
5) A quiz can have multiple mapping uploaded,though only the latest mapping would be considered to 
    restrict the student from attempting the quiz.

Requirement of the mapping file to be uploaded are:

1) The file should be in CSV(comma separated values) format.
2) It should have two fields.First field should be for usernames and second for IP addresses.


<img alt="" class="img-responsive" src="https://moodle.org/draftfile.php/2813149/user/draft/719237543/mcsv.png"/>

Fig. 9

3) Both the fields(username,ip) are required field,if even any one of the field is missing would lead to an error and the upload wouldn't proceed untill all the required fields are present in the csv file.Only registered and enrolled user's mapping would be uploaded rest all mappings will be skipped

<img alt="" class="img-responsive" src="https://moodle.org/draftfile.php/2813149/user/draft/719237543/m15.png"/>
Fig. 10


<img alt="" class="img-responsive" src="https://moodle.org/draftfile.php/2813149/user/draft/719237543/m13.png"/>
Fig. 11


<img alt="" class="img-responsive" src="https://moodle.org/draftfile.php/2813149/user/draft/719237543/m14.png"/>
Fig. 12


<img alt="" class="img-responsive" src="https://moodle.org/draftfile.php/2813149/user/draft/719237543/m9.png"/>
Fig. 13

<img alt="" class="img-responsive" src="https://moodle.org/draftfile.php/2813149/user/draft/719237543/m10.png"/>
Fig. 14

4) There should be one to one mapping between user and IP address,i.e each user should be mapped to only one IP address (in multiple mapping uploads,previous alloted IP would override with the latest one by default.)






















