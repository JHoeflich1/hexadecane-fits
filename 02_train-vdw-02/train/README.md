Set up nonbonded training scripts

conda activate evaluator-050

Manually create the /forcefield and targets/pure_data folders

python 03_Prepare_inputs.py -d ../create-targets/nonbonded_training_internal_alkanes_train.json -f ../../01_train-valence/04_fit-forcefield/fb-fit/result/optimize/openff-2.3.0-lipid-valence-v1.offxml


note that the settings on optimize in were pulled from sage2.3.0 run 
https://github.com/openforcefield/ash-sage-rc2/blob/main/02_fit-vdw/refit/optimize.in