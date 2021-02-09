The following example shows the evaluation of a model trained with the (dgl-ke)[https://github.com/awslabs/dgl-ke] package.

``` python
from openbiolink.evaluation.dataLoader import DataLoader
from openbiolink.evaluation.evaluation import Evaluator
from openbiolink.evaluation.negative_sampler import NegativeSampler

from dglke.models.infer import ScoreInfer
from dglke.utils import load_model_config

model_path = r""
num_neg = 1000


dl = DataLoader("HQ_DIR")
negative_sampler = NegativeSampler(dl, num_neg)

evaluator = Evaluator()

config = load_model_config(os.path.join(model_path, 'config.json'))
model = ScoreInfer(-1, config, model_path)
model.load_model()

test = dl.testing.mapped_triples
for i in range((int(len())):
    test_triple = test[i]
    
    pos_head = test_triple[0].reshape(1).long()
    pos_rel = test_triple[1].reshape(1).long()
    pos_tail = test_triple[2].reshape(1).long()

    neg_head, neg_tail = negative_sampler.sample(test_triple)
    neg_head = neg_head.long()
    neg_tail = neg_tail.long()

    pos_score = model.model.score(pos_head, pos_rel, pos_tail, triple_wise=True)
    neg_scores_head = model.model.score(neg_head, pos_rel, pos_tail, triplet_wise=True)
    neg_scores_tail = model.model.score(pos_head, pos_rel, neg_tail, triplet_wise=True)

    evaluator.update(pos_score, neg_scores_head)
    evaluator.update(pos_score, neg_scores_tail)

result = evaluator.result()
print(result)
```