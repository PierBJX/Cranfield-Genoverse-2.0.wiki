If you want to check the tree look here --> [tree](https://raw.githubusercontent.com/PierBJX/Genoverse-C3PO/master/Wiki/Images/tree.png?token=AVa21-vNoMwehr00LM6wVaxVQ3uu9Y6Eks5a6cDswA%3D%3D)
![tree](https://github.com/PierBJX/Genoverse-C3PO/blob/master/Wiki/Images/tree.png)

`Cranfield Genoverse 2.0
│   .gitignore
│   app.js
│   list-js.js
│   package-lock.json
│   package.json
│   README.md
│   tree.txt
│   webpack.config.js
│   
├───bin
│       www
│       
├───config
│       mongo.js
│       passport.js
│       
├───indexes
│       genomesorted.bam.bai
│       High_w0_Bud.filtered.vcf.gz.tbi
│       LA1972.distributed.markers.track.vcf.gz.tbi
│       LA1972.SNPs.unique.track.vcf.gz.tbi
│       Markers_sorted.gff3.gz.tbi
│       position.bed
│       Sol.2.50.fasta.gz.fai
│       
├───models
│       GenoverseInstance.js
│       User.js
│       
├───public
│   ├───css
│   │   │   controlPanel.css
│   │   │   fileDrop.css
│   │   │   font-awesome.css
│   │   │   fullscreen.css
│   │   │   genoverse.css
│   │   │   karyotype.css
│   │   │   loginpage.css
│   │   │   resizer.css
│   │   │   search.css
│   │   │   selectChromosome.css
│   │   │   style.css
│   │   │   tooltips.css
│   │   │   trackControls.css
│   │   │   
│   │   └───bootstrap
│   │       ├───css
│   │       │       bootstrap-theme.css
│   │       │       bootstrap-theme.css.map
│   │       │       bootstrap-theme.min.css
│   │       │       bootstrap-theme.min.css.map
│   │       │       bootstrap.css
│   │       │       bootstrap.css.map
│   │       │       bootstrap.min.css
│   │       │       bootstrap.min.css.map
│   │       │       
│   │       ├───fonts
│   │       │       glyphicons-halflings-regular.eot
│   │       │       glyphicons-halflings-regular.svg
│   │       │       glyphicons-halflings-regular.ttf
│   │       │       glyphicons-halflings-regular.woff
│   │       │       glyphicons-halflings-regular.woff2
│   │       │       
│   │       └───js
│   │               bootstrap.js
│   │               bootstrap.min.js
│   │               npm.js
│   │               
│   ├───fonts
│   │       fontawesome-webfont.eot
│   │       fontawesome-webfont.svg
│   │       fontawesome-webfont.ttf
│   │       fontawesome-webfont.woff
│   │       fontawesome-webfont.woff2
│   │       FontAwesome.otf
│   │       
│   ├───images
│   │       cranfield-logo-white.jpg
│   │       cranfield-logo.jpg
│   │       error404.gif
│   │       sort_handle.png
│   │       
│   └───javascript
│       │   configGenoverse.js
│       │   Genoverse.js
│       │   genoverse.min.js
│       │   list-species.js
│       │   Track.js
│       │   
│       ├───genomes
│       │       grch37.js
│       │       grch38.js
│       │       homo_sapiens.js
│       │       mus_musculus.js
│       │       tomato.js
│       │       
│       ├───html
│       │       getDataForConfig.js
│       │       
│       ├───lib
│       │   │   Base.js
│       │   │   BWReader.js
│       │   │   dalliance-lib.js
│       │   │   dalliance-lib.min.js
│       │   │   jDataView.js
│       │   │   jParser.js
│       │   │   jquery-ui.js
│       │   │   jquery.js
│       │   │   jquery.mousehold.js
│       │   │   jquery.mousewheel.js
│       │   │   jquery.tipsy.js
│       │   │   rtree.js
│       │   │   VCFReader.js
│       │   │   
│       │   └───dalliance
│       │       └───js
│       │               bam.js
│       │               bin.js
│       │               das.js
│       │               utils.js
│       │               
│       ├───plugins
│       │       controlPanel.js
│       │       fileDrop.js
│       │       focusRegion.js
│       │       fullscreen.js
│       │       karyotype.js
│       │       list-plugins.js
│       │       resizer.js
│       │       search.js
│       │       selectChromosome.js
│       │       tooltips.js
│       │       trackControls.js
│       │       
│       └───Track
│           │   Controller.js
│           │   Model.js
│           │   View.js
│           │   
│           ├───Controller
│           │       Sequence.js
│           │       Stranded.js
│           │       
│           ├───library
│           │   │   Chromosome.js
│           │   │   dbSNP.js
│           │   │   File.js
│           │   │   Gene.js
│           │   │   GeneExpression.js
│           │   │   Graph.js
│           │   │   HeteroSNPDensity.js
│           │   │   HighlightRegion.js
│           │   │   HomoSNPDensity.js
│           │   │   Legend.js
│           │   │   Scalebar.js
│           │   │   Scaleline.js
│           │   │   SNPDensity.js
│           │   │   Static.js
│           │   │   
│           │   ├───File
│           │   │       BAM.js
│           │   │       BED.js
│           │   │       BIGBED.js
│           │   │       BIGWIG.js
│           │   │       ftpBIGWIG.js
│           │   │       GFF.js
│           │   │       VCF.js
│           │   │       WIG.js
│           │   │       
│           │   └───Graph
│           │           Bar.js
│           │           Line.js
│           │           
│           ├───Model
│           │   │   File.js
│           │   │   Gene.js
│           │   │   GeneExpression.js
│           │   │   HeteroSNPDensity.js
│           │   │   HomoSNPDensity.js
│           │   │   Sequence.js
│           │   │   SequenceVariation.js
│           │   │   SNPDensity.js
│           │   │   Stranded.js
│           │   │   Transcript.js
│           │   │   
│           │   ├───File
│           │   │       BAM.js
│           │   │       BED.js
│           │   │       ftpBAM.js
│           │   │       ftpBIGWIG.js
│           │   │       GFF.js
│           │   │       VCF.js
│           │   │       WIG.js
│           │   │       
│           │   ├───Gene
│           │   │       Ensembl.js
│           │   │       
│           │   ├───Sequence
│           │   │       Ensembl.js
│           │   │       Fasta.js
│           │   │       
│           │   └───Transcript
│           │           Ensembl.js
│           │           
│           └───View
│               │   Gene.js
│               │   GFF.js
│               │   Sequence.js
│               │   Transcript.js
│               │   
│               ├───Gene
│               │       Ensembl.js
│               │       
│               ├───Sequence
│               │       Variation.js
│               │       
│               └───Transcript
│                       Ensembl.js
│                       
├───routes
│       index.js
│       instance.js
│       login.js
│       modify.js
│       utils.js
│       welcome.js
│       
├───views
│       alert.jade
│       error.jade
│       index.jade
│       instance.jade
│       login.jade
│       modify.jade
│       welcome.jade
│       
└───Wiki
    └───Images
            How_genome_browser_works.png
            Screenshot_genome_browser_page.png
            Screenshot_instance_page.png
            Screenshot_Login_page.png
            Screenshot_Welcome_page.png
            test
            
`
`Cranfield Genoverse 2.0



│   .gitignore



│   app.js



│   list-js.js



│   package-lock.json



│   package.json



│   README.md



│   tree.txt



│   webpack.config.js



│   



├───bin



│       www



│       



├───config



│       mongo.js



│       passport.js



│       



├───indexes



│       genomesorted.bam.bai



│       High_w0_Bud.filtered.vcf.gz.tbi



│       LA1972.distributed.markers.track.vcf.gz.tbi



│       LA1972.SNPs.unique.track.vcf.gz.tbi



│       Markers_sorted.gff3.gz.tbi



│       position.bed



│       Sol.2.50.fasta.gz.fai



│       



├───models



│       GenoverseInstance.js



│       User.js



│       



├───public



│   ├───css



│   │   │   controlPanel.css



│   │   │   fileDrop.css



│   │   │   font-awesome.css



│   │   │   fullscreen.css



│   │   │   genoverse.css



│   │   │   karyotype.css



│   │   │   loginpage.css



│   │   │   resizer.css



│   │   │   search.css



│   │   │   selectChromosome.css



│   │   │   style.css



│   │   │   tooltips.css



│   │   │   trackControls.css



│   │   │   



│   │   └───bootstrap



│   │       ├───css



│   │       │       bootstrap-theme.css



│   │       │       bootstrap-theme.css.map



│   │       │       bootstrap-theme.min.css



│   │       │       bootstrap-theme.min.css.map



│   │       │       bootstrap.css



│   │       │       bootstrap.css.map



│   │       │       bootstrap.min.css



│   │       │       bootstrap.min.css.map



│   │       │       



│   │       ├───fonts



│   │       │       glyphicons-halflings-regular.eot



│   │       │       glyphicons-halflings-regular.svg



│   │       │       glyphicons-halflings-regular.ttf



│   │       │       glyphicons-halflings-regular.woff



│   │       │       glyphicons-halflings-regular.woff2



│   │       │       



│   │       └───js



│   │               bootstrap.js



│   │               bootstrap.min.js



│   │               npm.js



│   │               



│   ├───fonts



│   │       fontawesome-webfont.eot



│   │       fontawesome-webfont.svg



│   │       fontawesome-webfont.ttf



│   │       fontawesome-webfont.woff



│   │       fontawesome-webfont.woff2



│   │       FontAwesome.otf



│   │       



│   ├───images



│   │       cranfield-logo-white.jpg



│   │       cranfield-logo.jpg



│   │       error404.gif



│   │       sort_handle.png



│   │       



│   └───javascript



│       │   configGenoverse.js



│       │   Genoverse.js



│       │   genoverse.min.js



│       │   list-species.js



│       │   Track.js



│       │   



│       ├───genomes



│       │       grch37.js



│       │       grch38.js



│       │       homo_sapiens.js



│       │       mus_musculus.js



│       │       tomato.js



│       │       



│       ├───html



│       │       getDataForConfig.js



│       │       



│       ├───lib



│       │   │   Base.js



│       │   │   BWReader.js



│       │   │   dalliance-lib.js



│       │   │   dalliance-lib.min.js



│       │   │   jDataView.js



│       │   │   jParser.js



│       │   │   jquery-ui.js



│       │   │   jquery.js



│       │   │   jquery.mousehold.js



│       │   │   jquery.mousewheel.js



│       │   │   jquery.tipsy.js



│       │   │   rtree.js



│       │   │   VCFReader.js



│       │   │   



│       │   └───dalliance



│       │       └───js



│       │               bam.js



│       │               bin.js



│       │               das.js



│       │               utils.js



│       │               



│       ├───plugins



│       │       controlPanel.js



│       │       fileDrop.js



│       │       focusRegion.js



│       │       fullscreen.js



│       │       karyotype.js



│       │       list-plugins.js



│       │       resizer.js



│       │       search.js



│       │       selectChromosome.js



│       │       tooltips.js



│       │       trackControls.js



│       │       



│       └───Track



│           │   Controller.js



│           │   Model.js



│           │   View.js



│           │   



│           ├───Controller



│           │       Sequence.js



│           │       Stranded.js



│           │       



│           ├───library



│           │   │   Chromosome.js



│           │   │   dbSNP.js



│           │   │   File.js



│           │   │   Gene.js



│           │   │   GeneExpression.js



│           │   │   Graph.js



│           │   │   HeteroSNPDensity.js



│           │   │   HighlightRegion.js



│           │   │   HomoSNPDensity.js



│           │   │   Legend.js



│           │   │   Scalebar.js



│           │   │   Scaleline.js



│           │   │   SNPDensity.js



│           │   │   Static.js



│           │   │   



│           │   ├───File



│           │   │       BAM.js



│           │   │       BED.js



│           │   │       BIGBED.js



│           │   │       BIGWIG.js



│           │   │       ftpBIGWIG.js



│           │   │       GFF.js



│           │   │       VCF.js



│           │   │       WIG.js



│           │   │       



│           │   └───Graph



│           │           Bar.js



│           │           Line.js



│           │           



│           ├───Model



│           │   │   File.js



│           │   │   Gene.js



│           │   │   GeneExpression.js



│           │   │   HeteroSNPDensity.js



│           │   │   HomoSNPDensity.js



│           │   │   Sequence.js



│           │   │   SequenceVariation.js



│           │   │   SNPDensity.js



│           │   │   Stranded.js



│           │   │   Transcript.js



│           │   │   



│           │   ├───File



│           │   │       BAM.js



│           │   │       BED.js



│           │   │       ftpBAM.js



│           │   │       ftpBIGWIG.js



│           │   │       GFF.js



│           │   │       VCF.js



│           │   │       WIG.js



│           │   │       



│           │   ├───Gene



│           │   │       Ensembl.js



│           │   │       



│           │   ├───Sequence



│           │   │       Ensembl.js



│           │   │       Fasta.js



│           │   │       



│           │   └───Transcript



│           │           Ensembl.js



│           │           



│           └───View



│               │   Gene.js



│               │   GFF.js



│               │   Sequence.js



│               │   Transcript.js



│               │   



│               ├───Gene



│               │       Ensembl.js



│               │       



│               ├───Sequence



│               │       Variation.js



│               │       



│               └───Transcript



│                       Ensembl.js



│                       



├───routes



│       index.js



│       instance.js



│       login.js



│       modify.js



│       utils.js



│       welcome.js



│       



├───views



│       alert.jade



│       error.jade



│       index.jade



│       instance.jade



│       login.jade



│       modify.jade



│       welcome.jade



│       



└───Wiki



    └───Images



            How_genome_browser_works.png



            Screenshot_genome_browser_page.png



            Screenshot_instance_page.png



            Screenshot_Login_page.png



            Screenshot_Welcome_page.png



            test



            






`

Cranfield Genoverse 2.0



│   .gitignore



│   app.js



│   list-js.js



│   package-lock.json



│   package.json



│   README.md



│   tree.txt



│   webpack.config.js



│   



├───bin



│       www



│       



├───config



│       mongo.js



│       passport.js



│       



├───indexes



│       genomesorted.bam.bai



│       High_w0_Bud.filtered.vcf.gz.tbi



│       LA1972.distributed.markers.track.vcf.gz.tbi



│       LA1972.SNPs.unique.track.vcf.gz.tbi



│       Markers_sorted.gff3.gz.tbi



│       position.bed



│       Sol.2.50.fasta.gz.fai



│       



├───models



│       GenoverseInstance.js



│       User.js



│       



├───public



│   ├───css



│   │   │   controlPanel.css



│   │   │   fileDrop.css



│   │   │   font-awesome.css



│   │   │   fullscreen.css



│   │   │   genoverse.css



│   │   │   karyotype.css



│   │   │   loginpage.css



│   │   │   resizer.css



│   │   │   search.css



│   │   │   selectChromosome.css



│   │   │   style.css



│   │   │   tooltips.css



│   │   │   trackControls.css



│   │   │   



│   │   └───bootstrap



│   │       ├───css



│   │       │       bootstrap-theme.css



│   │       │       bootstrap-theme.css.map



│   │       │       bootstrap-theme.min.css



│   │       │       bootstrap-theme.min.css.map



│   │       │       bootstrap.css



│   │       │       bootstrap.css.map



│   │       │       bootstrap.min.css



│   │       │       bootstrap.min.css.map



│   │       │       



│   │       ├───fonts



│   │       │       glyphicons-halflings-regular.eot



│   │       │       glyphicons-halflings-regular.svg



│   │       │       glyphicons-halflings-regular.ttf



│   │       │       glyphicons-halflings-regular.woff



│   │       │       glyphicons-halflings-regular.woff2



│   │       │       



│   │       └───js



│   │               bootstrap.js



│   │               bootstrap.min.js



│   │               npm.js



│   │               



│   ├───fonts



│   │       fontawesome-webfont.eot



│   │       fontawesome-webfont.svg



│   │       fontawesome-webfont.ttf



│   │       fontawesome-webfont.woff



│   │       fontawesome-webfont.woff2



│   │       FontAwesome.otf



│   │       



│   ├───images



│   │       cranfield-logo-white.jpg



│   │       cranfield-logo.jpg



│   │       error404.gif



│   │       sort_handle.png



│   │       



│   └───javascript



│       │   configGenoverse.js



│       │   Genoverse.js



│       │   genoverse.min.js



│       │   list-species.js



│       │   Track.js



│       │   



│       ├───genomes



│       │       grch37.js



│       │       grch38.js



│       │       homo_sapiens.js



│       │       mus_musculus.js



│       │       tomato.js



│       │       



│       ├───html



│       │       getDataForConfig.js



│       │       



│       ├───lib



│       │   │   Base.js



│       │   │   BWReader.js



│       │   │   dalliance-lib.js



│       │   │   dalliance-lib.min.js



│       │   │   jDataView.js



│       │   │   jParser.js



│       │   │   jquery-ui.js



│       │   │   jquery.js



│       │   │   jquery.mousehold.js



│       │   │   jquery.mousewheel.js



│       │   │   jquery.tipsy.js



│       │   │   rtree.js



│       │   │   VCFReader.js



│       │   │   



│       │   └───dalliance



│       │       └───js



│       │               bam.js



│       │               bin.js



│       │               das.js



│       │               utils.js



│       │               



│       ├───plugins



│       │       controlPanel.js



│       │       fileDrop.js



│       │       focusRegion.js



│       │       fullscreen.js



│       │       karyotype.js



│       │       list-plugins.js



│       │       resizer.js



│       │       search.js



│       │       selectChromosome.js



│       │       tooltips.js



│       │       trackControls.js



│       │       



│       └───Track



│           │   Controller.js



│           │   Model.js



│           │   View.js



│           │   



│           ├───Controller



│           │       Sequence.js



│           │       Stranded.js



│           │       



│           ├───library



│           │   │   Chromosome.js



│           │   │   dbSNP.js



│           │   │   File.js



│           │   │   Gene.js



│           │   │   GeneExpression.js



│           │   │   Graph.js



│           │   │   HeteroSNPDensity.js



│           │   │   HighlightRegion.js



│           │   │   HomoSNPDensity.js



│           │   │   Legend.js



│           │   │   Scalebar.js



│           │   │   Scaleline.js



│           │   │   SNPDensity.js



│           │   │   Static.js



│           │   │   



│           │   ├───File



│           │   │       BAM.js



│           │   │       BED.js



│           │   │       BIGBED.js



│           │   │       BIGWIG.js



│           │   │       ftpBIGWIG.js



│           │   │       GFF.js



│           │   │       VCF.js



│           │   │       WIG.js



│           │   │       



│           │   └───Graph



│           │           Bar.js



│           │           Line.js



│           │           



│           ├───Model



│           │   │   File.js



│           │   │   Gene.js



│           │   │   GeneExpression.js



│           │   │   HeteroSNPDensity.js



│           │   │   HomoSNPDensity.js



│           │   │   Sequence.js



│           │   │   SequenceVariation.js



│           │   │   SNPDensity.js



│           │   │   Stranded.js



│           │   │   Transcript.js



│           │   │   



│           │   ├───File



│           │   │       BAM.js



│           │   │       BED.js



│           │   │       ftpBAM.js



│           │   │       ftpBIGWIG.js



│           │   │       GFF.js



│           │   │       VCF.js



│           │   │       WIG.js



│           │   │       



│           │   ├───Gene



│           │   │       Ensembl.js



│           │   │       



│           │   ├───Sequence



│           │   │       Ensembl.js



│           │   │       Fasta.js



│           │   │       



│           │   └───Transcript



│           │           Ensembl.js



│           │           



│           └───View



│               │   Gene.js



│               │   GFF.js



│               │   Sequence.js



│               │   Transcript.js



│               │   



│               ├───Gene



│               │       Ensembl.js



│               │       



│               ├───Sequence



│               │       Variation.js



│               │       



│               └───Transcript



│                       Ensembl.js



│                       



├───routes



│       index.js



│       instance.js



│       login.js



│       modify.js



│       utils.js



│       welcome.js



│       



├───views



│       alert.jade



│       error.jade



│       index.jade



│       instance.jade



│       login.jade



│       modify.jade



│       welcome.jade



│       



└───Wiki



    └───Images



            How_genome_browser_works.png



            Screenshot_genome_browser_page.png



            Screenshot_instance_page.png



            Screenshot_Login_page.png



            Screenshot_Welcome_page.png



            test



            






Cranfield Genoverse 2.0
│   .gitignore
│   app.js
│   list-js.js
│   package-lock.json
│   package.json
│   README.md
│   tree.txt
│   webpack.config.js
│   
├───bin
│       www
│       
├───config
│       mongo.js
│       passport.js
│       
├───indexes
│       genomesorted.bam.bai
│       High_w0_Bud.filtered.vcf.gz.tbi
│       LA1972.distributed.markers.track.vcf.gz.tbi
│       LA1972.SNPs.unique.track.vcf.gz.tbi
│       Markers_sorted.gff3.gz.tbi
│       position.bed
│       Sol.2.50.fasta.gz.fai
│       
├───models
│       GenoverseInstance.js
│       User.js
│       
├───public
│   ├───css
│   │   │   controlPanel.css
│   │   │   fileDrop.css
│   │   │   font-awesome.css
│   │   │   fullscreen.css
│   │   │   genoverse.css
│   │   │   karyotype.css
│   │   │   loginpage.css
│   │   │   resizer.css
│   │   │   search.css
│   │   │   selectChromosome.css
│   │   │   style.css
│   │   │   tooltips.css
│   │   │   trackControls.css
│   │   │   
│   │   └───bootstrap
│   │       ├───css
│   │       │       bootstrap-theme.css
│   │       │       bootstrap-theme.css.map
│   │       │       bootstrap-theme.min.css
│   │       │       bootstrap-theme.min.css.map
│   │       │       bootstrap.css
│   │       │       bootstrap.css.map
│   │       │       bootstrap.min.css
│   │       │       bootstrap.min.css.map
│   │       │       
│   │       ├───fonts
│   │       │       glyphicons-halflings-regular.eot
│   │       │       glyphicons-halflings-regular.svg
│   │       │       glyphicons-halflings-regular.ttf
│   │       │       glyphicons-halflings-regular.woff
│   │       │       glyphicons-halflings-regular.woff2
│   │       │       
│   │       └───js
│   │               bootstrap.js
│   │               bootstrap.min.js
│   │               npm.js
│   │               
│   ├───fonts
│   │       fontawesome-webfont.eot
│   │       fontawesome-webfont.svg
│   │       fontawesome-webfont.ttf
│   │       fontawesome-webfont.woff
│   │       fontawesome-webfont.woff2
│   │       FontAwesome.otf
│   │       
│   ├───images
│   │       cranfield-logo-white.jpg
│   │       cranfield-logo.jpg
│   │       error404.gif
│   │       sort_handle.png
│   │       
│   └───javascript
│       │   configGenoverse.js
│       │   Genoverse.js
│       │   genoverse.min.js
│       │   list-species.js
│       │   Track.js
│       │   
│       ├───genomes
│       │       grch37.js
│       │       grch38.js
│       │       homo_sapiens.js
│       │       mus_musculus.js
│       │       tomato.js
│       │       
│       ├───html
│       │       getDataForConfig.js
│       │       
│       ├───lib
│       │   │   Base.js
│       │   │   BWReader.js
│       │   │   dalliance-lib.js
│       │   │   dalliance-lib.min.js
│       │   │   jDataView.js
│       │   │   jParser.js
│       │   │   jquery-ui.js
│       │   │   jquery.js
│       │   │   jquery.mousehold.js
│       │   │   jquery.mousewheel.js
│       │   │   jquery.tipsy.js
│       │   │   rtree.js
│       │   │   VCFReader.js
│       │   │   
│       │   └───dalliance
│       │       └───js
│       │               bam.js
│       │               bin.js
│       │               das.js
│       │               utils.js
│       │               
│       ├───plugins
│       │       controlPanel.js
│       │       fileDrop.js
│       │       focusRegion.js
│       │       fullscreen.js
│       │       karyotype.js
│       │       list-plugins.js
│       │       resizer.js
│       │       search.js
│       │       selectChromosome.js
│       │       tooltips.js
│       │       trackControls.js
│       │       
│       └───Track
│           │   Controller.js
│           │   Model.js
│           │   View.js
│           │   
│           ├───Controller
│           │       Sequence.js
│           │       Stranded.js
│           │       
│           ├───library
│           │   │   Chromosome.js
│           │   │   dbSNP.js
│           │   │   File.js
│           │   │   Gene.js
│           │   │   GeneExpression.js
│           │   │   Graph.js
│           │   │   HeteroSNPDensity.js
│           │   │   HighlightRegion.js
│           │   │   HomoSNPDensity.js
│           │   │   Legend.js
│           │   │   Scalebar.js
│           │   │   Scaleline.js
│           │   │   SNPDensity.js
│           │   │   Static.js
│           │   │   
│           │   ├───File
│           │   │       BAM.js
│           │   │       BED.js
│           │   │       BIGBED.js
│           │   │       BIGWIG.js
│           │   │       ftpBIGWIG.js
│           │   │       GFF.js
│           │   │       VCF.js
│           │   │       WIG.js
│           │   │       
│           │   └───Graph
│           │           Bar.js
│           │           Line.js
│           │           
│           ├───Model
│           │   │   File.js
│           │   │   Gene.js
│           │   │   GeneExpression.js
│           │   │   HeteroSNPDensity.js
│           │   │   HomoSNPDensity.js
│           │   │   Sequence.js
│           │   │   SequenceVariation.js
│           │   │   SNPDensity.js
│           │   │   Stranded.js
│           │   │   Transcript.js
│           │   │   
│           │   ├───File
│           │   │       BAM.js
│           │   │       BED.js
│           │   │       ftpBAM.js
│           │   │       ftpBIGWIG.js
│           │   │       GFF.js
│           │   │       VCF.js
│           │   │       WIG.js
│           │   │       
│           │   ├───Gene
│           │   │       Ensembl.js
│           │   │       
│           │   ├───Sequence
│           │   │       Ensembl.js
│           │   │       Fasta.js
│           │   │       
│           │   └───Transcript
│           │           Ensembl.js
│           │           
│           └───View
│               │   Gene.js
│               │   GFF.js
│               │   Sequence.js
│               │   Transcript.js
│               │   
│               ├───Gene
│               │       Ensembl.js
│               │       
│               ├───Sequence
│               │       Variation.js
│               │       
│               └───Transcript
│                       Ensembl.js
│                       
├───routes
│       index.js
│       instance.js
│       login.js
│       modify.js
│       utils.js
│       welcome.js
│       
├───views
│       alert.jade
│       error.jade
│       index.jade
│       instance.jade
│       login.jade
│       modify.jade
│       welcome.jade
│       
└───Wiki
    └───Images
            How_genome_browser_works.png
            Screenshot_genome_browser_page.png
            Screenshot_instance_page.png
            Screenshot_Login_page.png
            Screenshot_Welcome_page.png
            test
            
