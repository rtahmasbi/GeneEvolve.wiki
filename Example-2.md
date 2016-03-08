In the following example, you will simulate a population of size 3000 and evolve it for 10 generations. The correlation between mates is 0.



    /path/GeneEvolve \
    --file_gen_info par.pop1.info.txt \
    --file_hap_name par.pop1.hap_sample_address.txt \
    --file_recom_map Recom.Map.b37.50KbDiff \
    --file_cv_info par.pop1.cv_info.txt \
    --file_cvs par.pop1.cv_hap_files.txt \
    --no_output \
    --prefix out1


The file `par.pop1.info.txt` is:

    3000 0 p logit 20 0
    3000 0 p logit 20 0
    3000 0 p logit 20 0
    3000 0 p logit 20 0
    3000 0 p logit 20 0
    3000 0 p logit 20 0
    3000 0 p logit 20 0
    3000 0 p logit 20 0
    3000 0 p logit 20 0
    3000 0 p logit 20 0