First, we have to look for our LiDAR data, for spanish cities you can find every part of the country on LiDAR surveys. https://centrodedescargas.cnig.es/CentroDescargas/buscar-mapa

<img width="2080" height="1000" alt="image" src="https://github.com/user-attachments/assets/b64bf6d7-9c2a-4950-aaaf-a6a5ec6bbd45" />

After downloading, locate it in the directoy you want to work and generate all the output files. It should look like this:

<img width="1460" height="134" alt="image" src="https://github.com/user-attachments/assets/1560cb7a-67a9-438a-a19c-be795198dc41" />

From the repository directory, first run:

`python clipnbuildings_run.py -id /home/fabianh/GEO_CASES/BARCELONA/275-76/ -r 1000 -o /home/fabianh/GEO_CASES/BARCELONA/275-76/ --output_filename 275-76` 

This will generate the following files in the output directory:

<img width="1444" height="401" alt="image" src="https://github.com/user-attachments/assets/abbd5047-1fe7-427b-987f-222e0fbe8e07" />

The osm_buildings_polyprep has been already simplified in a way that works for CFD simulation in SOD2D. Otherwise, if you want the whole detail for wind-nn prediction, you should use osm_buildings and modify the config.json since the simplified one is written by default.

After this, you should run `$CITY4CFD/city4cfd /home/fabianh/GEO_CASES/BARCELONA/275-76/output/config.json  --output_dir /home/fabianh/GEO_CASES/BARCELONA/275-76/output/` with your City4CFD path.

Your output_Buildings.stl should look like this:

<img width="1293" height="814" alt="image" src="https://github.com/user-attachments/assets/79787b84-79d3-4f78-9e77-6e5b51624678" />

Congratulations! You have created a high-fidelity geometry file from your LiDAR dataset.