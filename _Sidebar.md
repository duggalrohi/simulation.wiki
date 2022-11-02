## notes

unless a normal is specified, the model is considered horizontal by default, [see results here](https://github.com/duggalrohi/simulation/tree/main/trials/simple_minc_1500m_long)

folium


Zip = [TfList[::-1], zList[::-1]] 
with open("list1.txt", "w") as file:
    for x in zip(*Zip):
        file.write("{0}\t{1}\n".format(*x))