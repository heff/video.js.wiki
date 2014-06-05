I use the myPlayer.src({}) function to load a new video in rtmp when I click the button. it not works, but if i change the url to a http address, it works. and the local file also works well. what should I do right now??

the code is shown below:


<script type="text/javascript">
$(document).ready(function() {
var myPlayer = videojs('testvideo');
                  myPlayer.src({type:"rtmp/mp4",src:"rtmp://off.bidirection.se/vod/&mp4:sample.mp4"});
                  myPlayer.load();
                  myPlayer.play();
                  
                  $("#accept").click(function(){
                                     myPlayer.src({type:"video/mp4",src:"rtmp://off.bidirection.se/vod/&mp4:Fast.mp4"});
                                     myPlayer.load();
                                     myPlayer.play();
                                     });
               });    
    </script>
<div>
    <video id="testvideo" class="video-js vjs-default-skin"
        controls preload="auto" width="640" height="264"
        poster="http://www.bidirection.se/bidi201308/wp-content/uploads/2013/10/sliderimg.jpg" >
        
        <track kind="captions" src="Friends.S02E01.The.One.with.Ross's.New Girlfriend.[BPDI].vtt" srclang="en" label="English" default>
            </video>
</div>
<button id="accept"> done</button>
</body>