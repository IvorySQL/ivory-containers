ARG BASEOS
ARG BASEVER
ARG PG_FULL
ARG IVY_FULL
ARG IVYO_VER
ARG PREFIX
FROM ${PREFIX}/ivorysql-postgres-gis-base:${BASEOS}-${IVY_FULL}-${IVYO_VER}-${BASEVER} AS step1

ARG BASEOS
ARG PACKAGER
ARG POSTGIS_VER=3.7.0

LABEL name="postgres-gis" \
	summary="Includes PostGIS extensions on top of highgo-ivory" \
	description="An identical image of highgo-ivory with the extra PostGIS packages added for users that require PostGIS." \
	io.k8s.description="postgres-gis container" \
	io.k8s.display-name="Highgo PostGIS" \
	io.openshift.tags="postgresql,postgres,postgis,spatial,geospatial,gis,map,database,ha,highgo,ivory,ivorysql"

USER 0

COPY centos-stream-9.repo /etc/yum.repos.d/centos-stream-9.repo

RUN ${PACKAGER} -y install --allowerasing \
		gcc \
		gcc-c++ \
		make \
		automake \
		autoconf \
		cmake \
		libtool \
		libxml2-devel \
		libtiff-devel \
		libcurl-devel \
		libjpeg-turbo-devel \
		libpng-devel \
		libwebp-devel \
		expat-devel \
		json-c-devel \
		libzstd-devel \
		lz4-devel \
		openssl-devel \
		zlib-devel \
		sqlite-devel \
		sqlite \
		protobuf-c-devel \
		protobuf-c-compiler \
		gmp-devel \
		pcre2-devel \
		pkgconf-pkg-config \
		which \
		findutils \
	&& ${PACKAGER} -y clean all

# PROJ and GDAL are kept at the versions already validated by the existing image.
ADD build/postgres-gis/proj-8.2.1.tar.gz /
RUN cd proj-8.2.1 \
	&& ./configure --prefix=/usr/local/proj-8.2.1 \
	&& make -j"$(nproc)" \
	&& make install

ADD build/postgres-gis/gdal-3.4.3.tar.gz /
RUN cd gdal-3.4.3 \
	&& sh autogen.sh \
	&& ./configure --prefix=/usr/local/gdal-3.4.3 --with-proj=/usr/local/proj-8.2.1 \
	&& make -j"$(nproc)" \
	&& make install

# PostGIS 3.7 requires GEOS 3.10+; GEOS 3.15+ enables all 3.7 features.
ADD build/postgres-gis/geos-3.15.1.tar.bz2 /
RUN cd geos-3.15.1 \
	&& cmake -S . -B build \
		-DCMAKE_BUILD_TYPE=Release \
		-DCMAKE_INSTALL_PREFIX=/usr/local/geos-3.15.1 \
		-DCMAKE_INSTALL_LIBDIR=lib \
	&& cmake --build build -j"$(nproc)" \
	&& cmake --install build

# PostGIS 3.7 is the first stable release with PostgreSQL 19 support.
ADD build/postgres-gis/postgis-${POSTGIS_VER}.tar.gz /
RUN cd postgis-${POSTGIS_VER} \
	&& ./configure \
		--with-pgconfig=/usr/local/ivorysql/ivorysql-6/bin/pg_config \
		--with-geosconfig=/usr/local/geos-3.15.1/bin/geos-config \
		--with-projdir=/usr/local/proj-8.2.1 \
		--with-gdalconfig=/usr/local/gdal-3.4.3/bin/gdal-config \
	&& make -j"$(nproc)" \
	&& make install

##############################################################################
# Runtime image
##############################################################################
FROM ${PREFIX}/ivorysql-postgres-gis-base:${BASEOS}-${IVY_FULL}-${IVYO_VER}-${BASEVER}

ARG BASEOS
ARG PACKAGER

LABEL name="postgres-gis" \
	summary="Includes PostGIS extensions on top of highgo-ivory" \
	description="An identical image of highgo-ivory with the extra PostGIS packages added for users that require PostGIS." \
	io.k8s.description="postgres-gis container" \
	io.k8s.display-name="Highgo PostGIS" \
	io.openshift.tags="postgresql,postgres,postgis,spatial,geospatial,gis,map,database,ha,highgo,ivory,ivorysql"

USER 0

COPY centos-stream-9.repo /etc/yum.repos.d/centos-stream-9.repo

RUN ${PACKAGER} -y install \
		libtiff \
		libcurl-minimal \
		gmp \
		sqlite-libs \
		protobuf-c \
		pcre2 \
		libgomp \
		libstdc++ \
		libxml2 \
		json-c \
		expat \
		libjpeg-turbo \
		libpng \
		libwebp \
		libzstd \
		lz4 \
		zlib \
	&& ${PACKAGER} -y clean all

RUN rm -rf /usr/local/ivorysql/ivorysql-6

COPY --from=step1 /usr/local/proj-8.2.1/lib /usr/local/proj-8.2.1/lib
COPY --from=step1 /usr/local/proj-8.2.1/share/proj /usr/local/proj-8.2.1/share/proj
COPY --from=step1 /usr/local/gdal-3.4.3/lib /usr/local/gdal-3.4.3/lib
COPY --from=step1 /usr/local/gdal-3.4.3/share/gdal /usr/local/gdal-3.4.3/share/gdal
COPY --from=step1 /usr/local/geos-3.15.1/lib /usr/local/geos-3.15.1/lib
COPY --from=step1 /usr/local/ivorysql/ivorysql-6 /usr/local/ivorysql/ivorysql-6

RUN printf '%s\n' \
		'/usr/local/geos-3.15.1/lib' \
		'/usr/local/proj-8.2.1/lib' \
		'/usr/local/gdal-3.4.3/lib' \
		'/usr/local/ivorysql/ivorysql-6/lib' \
		> /etc/ld.so.conf.d/ivorysql-gis.conf \
	&& ldconfig

ENV LD_LIBRARY_PATH="/usr/local/geos-3.15.1/lib:/usr/local/proj-8.2.1/lib:/usr/local/gdal-3.4.3/lib:/usr/local/ivorysql/ivorysql-6/lib" \
	PROJ_LIB="/usr/local/proj-8.2.1/share/proj" \
	PROJ_DATA="/usr/local/proj-8.2.1/share/proj" \
	GDAL_DATA="/usr/local/gdal-3.4.3/share/gdal"

# open up the postgres port
EXPOSE 5432 5866 5333

ADD bin/postgres-gis /opt/crunchy/bin/postgres

ENTRYPOINT ["/opt/crunchy/bin/uid_postgres.sh"]

USER 998

CMD ["/opt/crunchy/bin/start.sh"]
