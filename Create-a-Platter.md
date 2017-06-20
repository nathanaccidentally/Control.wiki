This page goes about creating a Control Platter. You might have been able to figure it out yourself, but these are just easy copy/paste. I use them myself :p.

## Creating a Platter
This is the most important part. These are your buttons!

```
UIBlurEffect *UIPlatterViewBlurNUMBER = [UIBlurEffect effectWithStyle:UIBlurEffectStyleExtraLight];
UIVisualEffectView *UIPlatterViewBlurNUMBEREffectView = [[UIVisualEffectView alloc] initWithEffect:UIPlatterViewBlurNUMBER]; // Adds to our Platter view NUMBER.
UIPlatterViewBlurNUMBEREffectView.frame = CGRectMake(origin.x, origin.y, 115, 115); // This makes the frame for our platter view. 🐙
[UIPlatterViewBlurNUMBEREffectView.layer setCornerRadius:13]; // Sets corner radius to the iOS default. (13)
[UIPlatterViewBlurNUMBEREffectView setClipsToBounds:YES]; // Sets clipsToBounds.
[self.view addSubview:UIPlatterViewBlurNUMBEREffectView]; // Should attach to the view controller.
```

## Platter Label
This is the label for your button thing.

```
UILabel *platterNUMBERLabel = [[UILabel alloc] initWithFrame:CGRectMake(10, 0, screen.size.width, 120)];
platterNUMBERLabel.text = @"Object";
platterNUMBERLabel.textColor = [UIColor blackColor];
platterNUMBERLabel.font = [UIFont fontWithName:@"Helvetica-bold" size:14];
[UIPlatterViewBlurNUMBEREffectView.contentView addSubview:platterNUMBERLabel]; // Adds our "Object" label to the content view of our blurred "Platter"
```

## Platter SubLabel
Give more context to your platter. (and fill space :p)

```
UILabel *platterNUMBERSubLabel = [[UILabel alloc] initWithFrame:CGRectMake(10, 20, screen.size.width, 120)];
platterNUMBERSubLabel.text = @"Living Room";
platterNUMBERSubLabel.textColor = [UIColor grayColor];
platterNUMBERSubLabel.font = [UIFont fontWithName:@"Helvetica-bold" size:14];
[UIPlatterViewBlurNUMBEREffectView.contentView addSubview:platterNUMBERSubLabel];
```

## Attaching an icon
I've already made a view for lights if you're doing that. Otherwise, create your own views dummy.

```
UIImageView *lightIconNUMBER = [[UIImageView alloc] initWithFrame:CGRectMake(10, 10, 18, 32.5)]; // Values came from the original image.
lightIconNUMBER.image = lightImage;
UIPlatterViewBlurNUMBEREffectView.contentView addSubview:lightIconNUMBER]; // Attaches to contentView.
```

This is about the only case after the rewrite where view numbers go from 0-1.

**After this step is complete, please log the completion for everyones sake.**

## Adding UITapGestureRecognizers.
Give it a good tap.

```
UITapGestureRecognizer *platterViewNUMBERTapped = [[UITapGestureRecognizer alloc] initWithTarget:self action:@selector(platterViewNUMBERTapped)]; // Calls our method if platter one is tapped.
[platterViewNUMBERTapped setNumberOfTapsRequired:1]; // Sets one tap required.
[UIPlatterViewBlurNUMBEREffectView.contentView addGestureRecognizer:platterViewNUMBERTapped];
```

This creates the recognizer to call our method. Here's how these should be structured.

## Methods!
This is where you interact with your API. This is NOT a template, this is just what I'm doing. I reccomend you do the same! I start by setting a static global variable, and changing it based on the platter state, that's what I'm checking against. I also use `[self showAlert]` to alert the user the data has been sent. I reccomend you use it too.

```
- (void)platterViewOneTapped {
    NSLog(@"PlatterViewOneTapped 🐙");
    
    if (isPlatterOneStateOn) {
        NSLog(@"Platter one is on! Turning it off.");
        
        // This handles if the light state is set to 'ON'.
        // If it is, we want to turn them off, like a switch.
        
        NSData *putBody = [@"{\"on\":false}" dataUsingEncoding:NSUTF8StringEncoding]; // The data we're sending.
        NSURL *platterAPIURL = [NSURL URLWithString:@"http://10.0.1.2/api/QcnzYHTkADNZEf6aMaOr0RoIV4lAHQWLkmcV4pei/lights/3/state"]; // The connection to our Hub.
        
        // Now we can talk to the Hub.
        
        NSMutableURLRequest *request = [[NSMutableURLRequest alloc] initWithURL:platterAPIURL]; // The API the platter calls.
        request.HTTPMethod = @"PUT"; // The method of our call.
        [request setHTTPBody:putBody]; // The body of our call.
        [[NSURLConnection alloc] initWithRequest:request delegate:self]; // Should send the request.
        
        [self showAlert]; // For confirming action.
        
        isPlatterOneStateOn = NO;
    } else {
        NSLog(@"Platter one is off. Turning it on.");
        
        NSData *putBody = [@"{\"on\":true}" dataUsingEncoding:NSUTF8StringEncoding]; // The data we're sending. Same as the last if statment.
        NSURL *platterAPIURL = [NSURL URLWithString:@"http://10.0.1.2/api/QcnzYHTkADNZEf6aMaOr0RoIV4lAHQWLkmcV4pei/lights/3/state"]; // The connection to our Hub.
        
        // Let's make another connection.
        
        NSMutableURLRequest *request = [[NSMutableURLRequest alloc] initWithURL:platterAPIURL];
        request.HTTPMethod = @"PUT";
        [request setHTTPBody:putBody];
        [[NSURLConnection alloc] initWithRequest:request delegate:self];
        
        [self showAlert];
        
        isPlatterOneStateOn = YES;
    }
}
```

And yep! Here's what I do in showAlert.

```
- (void)showAlert {
    UIAlertController* alert = [UIAlertController alertControllerWithTitle:@"Action Sent" message:@"Your action was sent to the device." preferredStyle:UIAlertControllerStyleAlert];
    
    UIAlertAction* defaultAction = [UIAlertAction actionWithTitle:@"Ok." style:UIAlertActionStyleDefault handler:^(UIAlertAction * action) {}];
    
    [alert addAction:defaultAction];
    [self presentViewController:alert animated:YES completion:nil];
}
```

That's about it!
