# Step-up face check in iOS

Asks for a face check only when a login or payment looks risky. I put this together in Swift for iOS.

Risk rules run on the backend. The capture page opens only when they fire.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Getting it running

1. Make a new iOS app in Xcode and copy the Swift files in.
2. Add `facerecognitionsdk.framework` to the target as Embed & Sign.
3. Fill in the license in `Check.swift` and run on an iPhone.

## Files

- `Check.swift`

## Things to know

The engine calls are slow enough that they should never run on the main queue.

Not production code. Review the thresholds before you ship anything.
