This is a simple application to test GUIDeFATE in real-life use and has helped identify many things I need to do yet.  The files including the modules and images are all in this the test environments archives.  Dependencies are Wx and Wx::Perl::Imagick for Wx and Tk, Image::Magick and MIME::Base64 for Tk

## Screenshot
![RPSLS Screenshot](https://github.com/saiftynet/GUIDeFATE/blob/master/images/rpsls.png?raw=true)
## The Code
```
#!/usr/bin/env perl 
#A test script that  plays Rock Paper Scissors Lizard Spock
#use GUIDeFATE 

use strict;
use warnings;
use GUIDeFATE qw<$frame>;

my $window=<<END;
+------------------------------------------------+
|T Rock Paper Scissors Lizard Spock              |
+------------------------------------------------+
|                                                |
| Play Rock Paper   +I------+                    |
| Scissors Lizard   |rock.jp|                    |
| Spock.  Click     |g      |                    |
| any button to     +-------+                    |
| play              { Rock  }                    |
|                                                |
|   +I------+                       +I------+    |
|   |Spock.j|       +I------+       |paper.j|    |
|   |pg     |       |sister.|       |pg     |    |
|   +-------+       |jpg    |       +-------+    |
|   { Spock }       +-------+       { Paper }    |
|                  I am ready                    |
|                                                |
|          +I------+         +I------+           |
|          |Lizard.|         |scissor|           |
|          |jpg    |         |s.jpg  |           |
|          +-------+         +-------+           |
|          {Lizard }         {Scissrs}           |
|                                                |
+------------------------------------------------+


END

my %rpsls = (rock     => {scissors => 'crush',
                          lizard   => 'crush',
                          file     => 'rock.jpg'},
             paper    => {rock     => 'cover',
                          spock    => 'disprove',
                          file     => 'paper.jpg'},
             scissors => {paper    => 'cut',
                          lizard   => 'decapitate',
                          file     => 'scissors.jpg'},
             lizard   => {spock    => 'poison',
                          paper    => 'eat',
                          file     => 'Lizard.jpg'},
             spock    => {scissors => 'smash',
                          rock     => 'vaporize',
                          file     => 'Spock.jpg'});

my $backend=$ARGV[0];
my $gui=GUIDeFATE->new($window,$backend);
my $frame=$gui->getFrame;
$gui->MainLoop;


#Subroutines called by clicking buttons
#function names are btn<id>
sub btn6 {  getResults("rock") ;   }
sub btn14{  getResults("spock");   }
sub btn15{  getResults("paper");   }
sub btn21{  getResults("lizard");  }
sub btn22{  getResults("scissors");}

#Function described by u/choroba at reddit
sub getResults{
	my $player= shift;
	my $computer=(keys %rpsls)[rand 5];
	
	# setImage takes the Filename, id number of subpanel
	$frame->setImage("Image12",$rpsls{$computer}{file}); 

	if ($rpsls{$player}{$computer}) {
       $frame->setLabel("stattext16","You $rpsls{$player}{$computer} me!");
    }
    elsif ($player eq $computer) {
       $frame->setLabel("stattext16","Draw");
    }
    else {
       $frame->setLabel("stattext16","I $rpsls{$computer}{$player} you!");
    }
}
```