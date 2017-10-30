# Functional Programming or Object Oriented Programming?

Nylo's more on the 'functional programming' side. But give me a bit of time to explain myself.

## Vectors

First of all, let's give a look in how Nylo works. Let's create a class vector:

    vector: {list int elements}

quick and dirty: a vector is a list of integers that we call "elements". Let's create a quick instance:

    vector gravity: 0, -9.81
    vector random: 5, 6, -19, 3

Looks good. Now, let's implement the module of vectors with abs:

    abs: {vector v | sqrt(sum(v.elements^2))}
    abs(vector(0,3,4)) // -> 5

Straightforward, right? Now, let's implement videos.

## Videos

What's a video? It's a list of images called frames, and an integer called framerate.

But before that, what's an image? it's a bi dimensional list of colors called pixels.

But before that, what's a color? It's an object made of three integers from 0 to 255 called r, g, b.

Let's code that.

    color: {int[>=0 and <256] r, g, b}
    image: {list list color pixels}
    video: {list image frames, int framerate}

Done. By the way, this is the *actual* definition of videos from the built-in graphics module. 

Now, let's implement a function to make a video from True Color to just **Grey Shades**!

    // a shade of grey is still an integers from 0 to 255, but we want it to be a color too,
    // so we'll set the r, g and b values to the shade
    grey_shade: {int[>=0 and <256] shade | r: shade; g: shade; b: shade}

    // Now, let's define the function to make a True Color just a shade of grey:
    // (the shade of grey will be the median value of r, g, b)
    to_grey_shade: {color c | grey_shade(sum(c['r', 'g', 'b'])/len(c['r', 'g', 'b']))}

    // define a grey_shade_image
    grey_shade_image: {list list grey_shade pixels}

    // define image -> grey_shade_image
    // loop through the two lists to call to_grey_shade with every pixel 
    to_grey_shade_image: {image i | grey_shade_image(i.pixels {line|
        line {pixel | to_grey_shade(pixels)}
    })}

    // define a grey_shade_video
    grey_shade_video: {list grey_shade_image frames, int framerate}

    // define to_grey_shade_video, looping every frame and making it grey shade
    to_grey_shade_video: {video v | grey_shade_video(
        v.frames {frame | to_grey_shade_image(frame)},
        v.framerate
    }

Done. You might say though, saving *every* rgb for *every* pixel for *every* frame, won't be too heavy on ram? Well, you are right. 

Let's say someone, somewhere, get to make a compressed list that works just like a normal list (I'm oversimplifying). We'd have the "compressed_list" class and the "to_compressed_list" function. We can now do something like:

    compressed_image: {compressed_list compressed_list colors pixels}
    to_compressed_image: {image i | compressed_image(compressed_list(i.pixels {line | compressed_list(line)}))
    compressed_video: {compressed_list compressed_image frames, int framerate}
    to_compressed_video: {video v | compressed_video(compressed_list(v.frames), v.framerate)}

Great! We have a compressed video!

Wait, what if we want to make grey shade a compressed video?

    compressed_video test: load_random_compressed_video() // let's make a random video

    to_grey_shade_video(test) // works flawlessly

Ah, is it that simple? Well, give a look. Remember, to_gray_shade_video should work with all normal videos:

    nylo> test is_a video
    <- true

the compressed_video is a video, because it has the same proprieties, and therefore behaves in the same way. Hurrah!
