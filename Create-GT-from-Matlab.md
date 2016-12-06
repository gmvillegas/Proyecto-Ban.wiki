M=imread('Mask1.png');
[rs,cl,bn]=size(M);
TM= zeros(rs,cl);

[x1,y1]=find(M(:,:,1)==0 & M(:,:,2)==0 & M(:,:,3)== 255);
for i=1:length(x1)
TM(x1(i),y1(i))=1;
end

[x2,y2]=find(M(:,:,1)==0 & M(:,:,2)==255 & M(:,:,3)== 0);
for i=1:length(x2)
TM(x2(i),y2(i))=2;
end

[x3,y3]=find(M(:,:,1)==255 & M(:,:,2)==0 & M(:,:,3)== 255);
for i=1:length(x3)
TM(x3(i),y3(i))=3;
end

[x4,y4]=find(M(:,:,1)==0 & M(:,:,2)==255 & M(:,:,3)== 255);
for i=1:length(x4)
TM(x4(i),y4(i))=4;
end


[x5,y5]=find(M(:,:,1)==128 & M(:,:,2)==128 & M(:,:,3)== 0);
for i=1:length(x5)
TM(x5(i),y5(i))=5;
end

[x6,y6]=find(M(:,:,1)==255 & M(:,:,2)==0 & M(:,:,3)== 0);
for i=1:length(x6)
TM(x6(i),y6(i))=6;
end

[x7,y7]=find(M(:,:,1)==255 & M(:,:,2)==255 & M(:,:,3)== 0);
for i=1:length(x7)
TM(x7(i),y7(i))=7;
end

[x8,y8]=find(M(:,:,1)==255 & M(:,:,2)==255 & M(:,:,3)== 255);
for i=1:length(x8)
TM(x8(i),y8(i))=0;
end

[x9,y9]=find(M(:,:,1)==0 & M(:,:,2)==0 & M(:,:,3)== 0);
for i=1:length(x9)
TM(x9(i),y9(i))=0;
end

figure;imagesc(TM(:,:))
figure;imagesc(M(:,:,:))
>> save('GT_3.mat','TM','-v7.3')