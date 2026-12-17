source 'https://rubygems.org/'

gem 'rake'
gem 'rqrcode'

gem 'jekyll', '~> 4'
gem 'minima', github: 'jekyll/minima', ref: 'master'
group :jekyll_plugins do
	install_if !ENV['JEKYLL_NO_ARCHIVE'] do
		gem 'jekyll-archives'
		gem 'jekyll-feed'
		gem 'jekyll-sitemap'
	end
	gem 'jekyll-paginate-v2', github: 'sverrirs/jekyll-paginate-v2', ref: 'master'
	gem 'jekyll-toc'
	gem 'jekyll-seo-tag'
end
gem 'wdm', install_if: Gem.win_platform?
gem 'webrick', install_if: RUBY_VERSION >= '3.0.0'

gem 'mdl'
gem 'mini_racer'
gem 'msgpack'
gem 'fiddle'

# https://github.com/Shopify/liquid/pull/1832/changes#diff-30e7bb6392c781b98c058c04589e1428780d06cd10f4d129c299defd217a803dR32
gem 'bigdecimal', install_if: RUBY_VERSION >= '3.4.0'
