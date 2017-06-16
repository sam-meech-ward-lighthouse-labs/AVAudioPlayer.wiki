# AVFoundation
 
[Apple's AVFoundation Docs](https://developer.apple.com/av-foundation/)
 
## Playing Audio
 
The easiest way to play sounds is to use an audio player (AVAudioPlayer). We're just going to play a simple mp3 file using an AVAudioPlayer. An AVAudioPlayer can only play one sound, but multiple sounds or files can be played by creating multiple AVAudioPlayers. 
 
* Download the `mario_its_me.wav` audio file from the root directory of [this repo](https://github.com/sam-meech-ward-lighthouse-labs/AVAudioPlayer), you will need to download the entire repo. This is the audio file we will be playing so add it to your project by dragging it into the side bar.
 
![Imgur](http://i.imgur.com/1joJn3c.png)
 
* Go to your view controller and import the AVFoundation Framework.
 
```objective-c
#import <AVFoundation/AVFoundation.h>
```
 
* Create a new Audio Player property in your view controller that we will use to play the audio file:
 
```objective-c
@property (nonatomic, strong) AVAudioPlayer *audioPlayer;
```
 
* Next we are going to initialize this audio player object. An audio player is always initialized with the sound that it's going to play. This sound can be either an audio file (like a local file on your app) or a piece of audio Data (when the data is in memory but doesn't exist on a file). 
* Add the following code to your `viewDidLoad`
 
```objective-c
- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading the view, typically from a nib.
    
    NSString *filePath = [NSString stringWithFormat:@"%@/mario_its_me.wav", [[NSBundle mainBundle] resourcePath]]; // 1
    NSURL *url = [NSURL fileURLWithPath:filePath];
    
    NSError *error = nil;
    self.audioPlayer = [[AVAudioPlayer alloc] initWithContentsOfURL:url error:&error]; // 2
    
    if (error) { // 3
        // There was an error creating the audio player
        NSLog(@"error: %@", error.localizedDescription);
    }
}
```
 
1. Create a url to a local audio file. When we want to reference an audio file in our app, we can't just use it's name like we can when creating images. Instead we have to get it's path within our application and create a local URL to that path.
2. Initialize the audio player with that audio file. There may be an error when attempting this, like the audio file may not exist or might be a bad format, so we pass in a reference to an error object here. 
3. If any errors do occur, the error object will be initialized and we can use it to determine what went wrong. Otherwise we can assume everything worked out fine, and we're done.
 
Now that we have our audio player initialized with the file, we're ready to play it. Let's add a button to our view controller, and play the audio file everytime a user taps on it.
 
* Create a new button in your view controller and connect it to an IBAction.
* Add the following code to your action:
 
```objective-c
- (IBAction)playAudio:(id)sender {
    [self.audioPlayer prepareToPlay]; // 1
    [self.audioPlayer play]; // 2
}
```
 
1. To play a sound, we first want to tell the audio player to `prepareToPlay` which will allow the player to set up it's buffers and prepare the hardware (speakers). 
2. Once we're prepared, the only thing left to do is play. You should now hear the audio when you press your button.
 
 
> *Note*:
Having created and initialized an audio player, you must retain it, typically by assigning it to an instance property. Assigning an audio player to a local variable and telling it to play, and hearing nothing — because the player has gone out of existence immediately, before it has a chance even to start playing — is a common beginner mistake.
programming-ios-10
 
 
## Stopping audio
 
It is common these days to have a play button that doubles as a pause or stop button. Change your play audio action code to toggle between playing and stopping the audio file.
 
```objective-c
- (IBAction)toggleAudio:(id)sender {
    if ([self.audioPlayer isPlaying]) { // 1
        [self.audioPlayer stop]; // 2
    } else {
        [self.audioPlayer prepareToPlay]; // 3
        [self.audioPlayer play];
    }
}
```
 
1. Check if the current audio file is playing.
2. If audio is playing, stop the audio.
3. Otherwise, play the audio.
 
 
## AVAudioPlayerDelegate
 
Like everything else in iOS `AVAudioPlayer` has a delegate so that it can notify us about helpful information, like when an audio file finishes playing. Look at the [AVAudioPlayerDelegate Documentation](https://developer.apple.com/reference/avfoundation/avaudioplayerdelegate) to see the possible methods you can use.