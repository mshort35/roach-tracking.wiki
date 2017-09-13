Welcome to the roach-tracking wiki!

`clear all `
`clc`
`roach_large=VideoReader('Large roach_Trial_1.mp4');`
`n_frames=roach_large.NumberOfFrames;`
`roach_write=VideoWriter('large_roach_crop');`
`open(roach_write);`

`%coordinates defining cropped area`
`x1=630;`
`y1=250;`
`x2=899;`
`y2=909;`

`%crop and grayscale`
`img=zeros(y2-y1+1,x2-x1+1,5);`
`counter=0;`
`for i=147:151`
`counter=counter+1;`
`im=read(roach_large,i);`
`imc=imcrop(im,[x1 y1 x2-x1 y2-y1]);`
`imc=rgb2gray(imc);`
`img(:,:,counter)=imc(:,:,1);`
`end`

`background=mean(img,3);`
`background=uint8(background);`
`imwrite(background,'test.png');`

`%crop rest of the frames and subtract background`
`images=zeros(y2-y1+1,x2-x1+1,147);`
`for j=1:147`
`sample=read(roach_large,j);`
`sample_c=imcrop(sample,[x1 y1 x2-x1 y2-y1]);`
`sample_c=rgb2gray(sample_c);`

`new_image=background-sample_c;`
`h=fspecial('average',[3 3]);`
`filt_image=imfilter(new_image,h);`
`images(:,:,j)=filt_image(:,:,1);`
`end `

`%manual threshold`
`images=uint8(images);`
`for k=1:numel(images);`
    `if images(k) < 40`
       `images(k) = 0;`
    `end`
`end`

`%make a video`
`for j=1:147`
`writeVideo(roach_write,images(:,:,j))`
`end `
`close(roach_write);`