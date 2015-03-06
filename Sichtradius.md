=== Sichtradius ===

Der Sichtradius wird in mehreren Schritten ermittelt.

Die Grundlage bildet folgender Pseudoce dieser gibt alle Kacheln im Radius "radius" zurück, die um die Kachel tile liegen.

	public Set<Tile> getTilesInRadius(Tile tile, int radius) {
		Set<Tile> tiles = new HashSet<Tile>();

		for (Tile locOffset : getTilesOffsetRadius(radius)) {
			Tile newLoc = getTile(tile, locOffset);
			tiles.add(newLoc);
		}

		return tiles;
	}


Pseudocode zum ermitteln des offstes mit einem bestimmten Radius:

	private Set<Tile> getTilesOffsetRadius(int radius) {
		Set<Tile> vOffsets = new HashSet<Tile>();
		int mx = radius;
		for (int row = -mx; row <= mx; ++row) {
			for (int col = -mx; col <= mx; ++col) {
				int d = row * row + col * col;
				if (d <= radius * radius) {
					vOffsets.add(new Tile(row, col));
				}
			}
		}
		return vOffsets;
	};

Pseudocode der eine Kachel zurück gibt, auf die der offset addiert wird:

	public Tile getTile(Tile tile, Tile offset) {
		int row = (tile.getRow() + offset.getRow()) % rows;
		if (row < 0) {
			row += rows;
		}
		int col = (tile.getCol() + offset.getCol()) % cols;
		if (col < 0) {
			col += cols;
		}
		return new Tile(row,col);
	}
