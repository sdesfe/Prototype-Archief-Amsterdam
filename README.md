# Prototype Archief Amsterdam

**Live site: https://sdesfe.github.io/Prototype-Archief-Amsterdam/**

Interactive prototype: 100 Kabinetfotos from the Amsterdam City Archives (collection 10005) clustered by visual similarity.

- Pick a photograph to see its cluster; adjust the similarity threshold and which kinds of photographs appear.
- Similarity: cosine similarity of `google/siglip2-base-patch16-224` image embeddings, computed once in Python.
- Images: low-resolution captures of previews from beta.archief.amsterdam (Stadsarchief Amsterdam).

Student prototype, UvA Cultural Data Analysis.
