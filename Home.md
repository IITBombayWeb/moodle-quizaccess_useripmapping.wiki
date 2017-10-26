<h3>Moodle Plugin - User-IP mapping quiz access rule</h3>
<h4><br></h4>
<h4>Need&nbsp;<br></h4>
<p>1) If we want to restrict a user to attempt the quiz only from a pre-allocated location(e.g IP address).</p>
<p>2) To have a record of from which all locations the quiz was attempted and by whom.</p>
<h4><br></h4>
<h4>Solution&nbsp;<br></h4>
<p>Users appearing for the quiz need to be mapped with an IP address.
    <br></p>
<h4><br></h4>
<h4>Installation&nbsp;</h4>
<p>1) Download and unzip the zip file.</p>
<p>2) Place the plugin folder in the <b><i>" /mod/quiz/accessrule&nbsp; " </i></b>subdirectory.</p>
<p>3) Remove the accessrule_navigation_patch.txt file from the <b><i>" /mod/quiz/accessrule/useripmapping " </i></b>subdirectory and place it under&nbsp;</p><p><b><i>&nbsp; &nbsp; " /mod/quiz/&nbsp; "</i></b>.</p>
<p>4) Apply the patch by&nbsp;</p>
<p>&nbsp; &nbsp;i) navigating to the folder</p>
<p>&nbsp; ii) executing following command in the command prompt</p>
<p>&nbsp; &nbsp; &nbsp; &nbsp;patch -p3 &lt; accessrule_navigation_patch.txt<img src="https://moodle.org/brokenfile.php#/2813149/user/draft/61972863/m1%20%281%29.png" alt="" width="733" height="131" class="img-responsive atto_image_button_text-bottom"></p><p>
    <img src="https://moodle.org/draftfile.php/2813149/user/draft/983440794/m1%20%282%29.png" alt="" width="733" height="131" class="img-responsive atto_image_button_text-bottom"></p><p>&nbsp; Fig. 1 navigate to the quiz folder and run above cmd.</p><p><img src="https://moodle.org/draftfile.php/2813149/user/draft/983440794/m2%20%282%29.png" alt="" width="734" height="123" class="img-responsive atto_image_button_text-bottom"><br></p><p>&nbsp; Fig. 2&nbsp; After successful patch application.<img src="https://moodle.org/brokenfile.php#/2813149/user/draft/61972863/m2%20%281%29.png" alt="" width="734" height="123" class="img-responsive atto_image_button_text-bottom"><br></p>

<p>5) Visit <i><b>http://yoursite.com/admin</b></i> to finish the installation</p>
<p>6) Complete the installation by clicking on “Upgrade Moodle database now”,click on continue after the success notification appears on the page.</p><p><br></p>
<h4><img src="https://moodle.org/draftfile.php/2813149/user/draft/983440794/m3%20%281%29.png" alt="" width="1145" height="535" class="img-responsive atto_image_button_text-bottom"><br></h4>

<p>
    <img src="https://moodle.org/brokenfile.php#/2813149/user/draft/61972863/m3.png" alt="" width="1145" height="535" class="img-responsive atto_image_button_text-bottom"><br></p>

<p>&nbsp; &nbsp;Fig. 3 Notification shown on moodle/admin page.</p><p><img src="https://moodle.org/draftfile.php/2813149/user/draft/983440794/m4%20%281%29.png" alt="" width="1144" height="247" class="img-responsive atto_image_button_text-bottom"></p><p>&nbsp; &nbsp; Fig. 4&nbsp; Plugin installed successfully<img src="https://moodle.org/brokenfile.php#/2813149/user/draft/61972863/m4.png" alt="" width="1144" height="247" class="img-responsive atto_image_button_text-bottom"><br></p>

<h4>Usage&nbsp;</h4>
<p>To use this plugin,follow below two steps.</p>
<p>1) Enable "Enable user-IP mapping",in Quiz Settings(it can be done while creating the quiz
    <br></p>
<p>&nbsp; &nbsp; &nbsp;or after creating,by visiting Edit Settings)</p>
<p>2) Check "Allow Unmapped" if you want to allow the unmapped users to attempt the quiz.If left&nbsp;</p>
<p>&nbsp; &nbsp; unchecked,unmapped users would not be allowed to attempt the quiz.</p>

<p><img src="https://moodle.org/draftfile.php/2813149/user/draft/983440794/m5%20%281%29.png" alt="" width="642" height="334" class="img-responsive atto_image_button_text-bottom"></p><p>&nbsp; &nbsp;Fig. 5&nbsp; Select Yes to enable the plugin.<img src="https://moodle.org/brokenfile.php#/2813149/user/draft/61972863/m5.png" alt="" width="642" height="334" class="img-responsive atto_image_button_text-bottom"><br></p>

<p>3) User-IP mapping can be managed in the quiz administration block.</p>
<p>&nbsp; &nbsp;Quiz administration block-&gt;Access Rule-&gt;User-IP Mapping-&gt;Import user-IP mappings.
    <br></p>

<p><img src="https://moodle.org/draftfile.php/2813149/user/draft/983440794/m6%20%281%29.png" alt="" width="956" height="512" class="img-responsive atto_image_button_text-bottom"><img src="https://moodle.org/brokenfile.php#/2813149/user/draft/61972863/m6.png" alt="" width="956" height="512" class="img-responsive atto_image_button_text-bottom"><br></p>
<p>&nbsp; &nbsp; Fig. 6 Navigate to quiz administration block to manage user-IP mappings.</p><p><br></p><p><img src="https://moodle.org/draftfile.php/2813149/user/draft/983440794/m7%20%281%29.png" alt="" width="961" height="308" class="img-responsive atto_image_button_text-bottom"><br></p><p>&nbsp;</p><p>&nbsp; &nbsp; Fig. 7 Import new mappings or edit existing ones.</p><p><br></p><p><img src="https://moodle.org/draftfile.php/2813149/user/draft/983440794/m8%20%281%29.png" alt="" width="962" height="603" class="img-responsive atto_image_button_text-bottom"><br></p>
<p><img src="https://moodle.org/brokenfile.php#/2813149/user/draft/61972863/m7.png" alt="" width="961" height="308" class="img-responsive atto_image_button_text-bottom"><br></p>
<p>&nbsp; Fig. 8 Upload csv file containing list of mappings.</p><p><br></p>


<p>4) User-IP mappings are quiz dependent.For every quiz you wish to use this plugin,a mapping list should be uploaded again from their respective quiz administration block.
    <br></p>
<p>5) A quiz can have multiple mapping uploaded,though only the latest mapping would be considered to restrict the student from attempting the quiz.</p>
<p><span style="color:rgb(110,171,46);font-size:16px;"><br></span></p>
<p><span style="color:rgb(110,171,46);font-size:16px;">Requirement of the mapping file to be uploaded are:</span>
    <br></p>
<p>1) The file should be in CSV(comma separated values) format.
    <br></p><p>2) It should have two fields.First field should be for usernames and second for IP addresses.<br></p>

<p><img src="https://moodle.org/draftfile.php/2813149/user/draft/983440794/mcsv%20%282%29.png" alt="" width="179" height="74" class="img-responsive atto_image_button_text-bottom"></p><p>Fig. 9 Sample csv mapping file<img src="https://moodle.org/brokenfile.php#/2813149/user/draft/61972863/mcsv.png" alt="" width="179" height="74" class="img-responsive atto_image_button_text-bottom"><br></p>

<p>3) Both the fields(username,ip) are required field,if even any one of the field is missing would lead to an error and the upload wouldn't proceed untill all the required fields are present in the csv file.Only registered and enrolled user's mapping would be uploaded rest all mappings will be skipped
    <br></p>

<p>
<img src="https://moodle.org/brokenfile.php#/2813149/user/draft/61972863/m15.png" alt="" width="987" height="624" class="img-responsive atto_image_button_text-bottom"><br></p>

<p><img src="https://moodle.org/draftfile.php/2813149/user/draft/983440794/m15%20%281%29.png" alt="" width="987" height="624" class="img-responsive atto_image_button_text-bottom"></p><p><br></p><p>&nbsp; Fig. 10 Error thrown as both username and ip entries are not present in all records.</p><p><img src="https://moodle.org/draftfile.php/2813149/user/draft/983440794/m13%20%281%29.png" alt="" width="987" height="572" class="img-responsive atto_image_button_text-bottom"><img src="https://moodle.org/brokenfile.php#/2813149/user/draft/61972863/m13.png" alt="" width="987" height="572" class="img-responsive atto_image_button_text-bottom"><br></p>

<p>&nbsp; &nbsp;Fig. 11 List contained records having users not registered and not enrolled.</p><p><img src="https://moodle.org/draftfile.php/2813149/user/draft/983440794/m14%20%281%29.png" alt="" width="959" height="341" class="img-responsive atto_image_button_text-bottom"><br></p><p>&nbsp; &nbsp; &nbsp; Fig. 12 Not registered and not enrolled users mapping will skipped while uploading.</p><p><img src="https://moodle.org/draftfile.php/2813149/user/draft/983440794/m9%20%281%29.png" alt="" width="956" height="555" class="img-responsive atto_image_button_text-bottom"><br></p><p>&nbsp; &nbsp; Fig. 13 An sample file with accepted mapping records.</p><p><img src="https://moodle.org/draftfile.php/2813149/user/draft/983440794/m10%20%281%29.png" alt="" width="963" height="301" class="img-responsive atto_image_button_text-bottom"><img src="https://moodle.org/brokenfile.php#/2813149/user/draft/61972863/m14.png" alt="" width="959" height="341" class="img-responsive atto_image_button_text-bottom"><br></p>


<p>&nbsp; &nbsp; &nbsp; Fig. 14 All mappings were successfully added.<img src="https://moodle.org/brokenfile.php#/2813149/user/draft/61972863/m9.png" alt="" width="956" height="555" class="img-responsive atto_image_button_text-bottom"><br></p>

<p>4) There should be one to one mapping between user and IP address,i.e each user should be mapped to only one IP address (in multiple mapping uploads,previous alloted IP would override with the latest one by default.)<img src="https://moodle.org/brokenfile.php#/2813149/user/draft/61972863/m10.png" alt="" width="963" height="301" class="img-responsive atto_image_button_text-bottom"><br></p>
